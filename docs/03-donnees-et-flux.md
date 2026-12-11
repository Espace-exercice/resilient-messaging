# 03 — Données et flux

| Attribut | Valeur |
| --- | --- |
| Statut | Livré (prompt 2), révisé (prompt 4 : autorisation par objet de la synchronisation, présence de `device_id` ; prompt 5 : établissement de la connexion temps réel, rétention des pièces jointes, FMEA ; prompt 6 : stockage historique des messages, souscriptions côté serveur) |
| Référentiel | [CLAUDE.md](../CLAUDE.md) |
| Documents liés | [README.md](../README.md), [01 — Cadrage et NFR](01-cadrage-et-nfr.md), [02 — Architectures couplées](02-architectures-couplees.md), [ADR-001](../adr/001-uuidv7-et-idempotence.md) |
| Identifiants introduits | `DEC-16` à `DEC-22`, `DEC-29`, `FM-xx` (modes de défaillance) |

Ce document spécifie le modèle de données, les identifiants et leur ordre, le stockage serveur et local, les cinématiques critiques et la matrice FMEA. Il s'appuie sur les composants des plans P1 à P4 décrits dans [02 — Architectures couplées](02-architectures-couplees.md). Les champs cités ici sont des champs logiques : leur forme exacte (types, formats, codes d'erreur) est fixée par les contrats [api/openapi.yaml](../api/openapi.yaml) et [api/asyncapi.yaml](../api/asyncapi.yaml), qui reprennent à l'identique les noms du §3.4 de [CLAUDE.md](../CLAUDE.md).

## 1. Modèle conceptuel de données

### 1.1 Diagramme entité-association

Les clés étrangères entre clusters PostgreSQL (par exemple de `MESSAGE` vers `DEVICE`) sont des références logiques, non contraintes par la base : chaque contexte possède ses données (DEC-01).

```mermaid
erDiagram
    USER ||--o{ DEVICE : "possède"
    USER ||--o{ MEMBERSHIP : "adhère"
    CONVERSATION ||--o{ MEMBERSHIP : "regroupe"
    CONVERSATION ||--|| MLS_GROUP : "est chiffrée par"
    CONVERSATION ||--o{ MESSAGE : "contient"
    DEVICE ||--o{ MESSAGE : "émet"
    MESSAGE |o--o{ ATTACHMENT : "référence"
    CONVERSATION ||--o{ ATTACHMENT : "rattache"
    DEVICE ||--o{ DELIVERY_POINTER : "tient"
    CONVERSATION ||--o{ DELIVERY_POINTER : "concerne"
    USER ||--o{ READ_POINTER : "tient"
    CONVERSATION ||--o{ READ_POINTER : "concerne"
    DEVICE ||--o{ KEY_PACKAGE : "publie"

    USER {
        uuid user_id PK
        text keycloak_subject UK
        text status
        timestamptz created_at
    }
    DEVICE {
        uuid device_id PK
        uuid user_id FK
        text dpop_jkt UK "empreinte de la clé DPoP"
        text platform
        text status "active ou revoked"
        timestamptz registered_at
    }
    CONVERSATION {
        uuid conversation_id PK
        text kind "direct ou group"
        int member_count "500 au plus"
        timestamptz created_at
    }
    MEMBERSHIP {
        uuid conversation_id PK
        uuid user_id PK
        text role "owner, admin ou member"
        uuid joined_at_msg_id
    }
    MLS_GROUP {
        bytea group_id PK
        uuid conversation_id FK
        bigint epoch
        int ciphersuite
    }
    MESSAGE {
        uuid msg_id PK "UUIDv7 attribué par le serveur"
        uuid conversation_id FK
        uuid sender_device_id FK
        uuid sender_user_id
        uuid client_msg_id "valeur de Idempotency-Key"
        text wire_format "format MLS"
        bigint mls_epoch
        bytea ciphertext
        int size_bytes
    }
    ATTACHMENT {
        uuid attachment_id PK
        uuid conversation_id FK
        uuid uploader_device_id FK
        uuid msg_id FK "nul tant que non référencée"
        bigint declared_size
        text declared_type
        text sha256
        text state
    }
    DELIVERY_POINTER {
        uuid device_id PK
        uuid conversation_id PK
        uuid last_delivered_msg_id
        timestamptz updated_at
    }
    READ_POINTER {
        uuid user_id PK
        uuid conversation_id PK
        uuid last_read_msg_id
        timestamptz updated_at
    }
    KEY_PACKAGE {
        uuid key_package_id PK
        uuid device_id FK
        bytea key_package_ref UK
        int ciphersuite
        timestamptz expires_at
    }
```

### 1.2 Propriété, stockage et volumétrie

| Entité | Contexte | Cluster et schéma | Volumétrie | Rétention |
| --- | --- | --- | --- | --- |
| `USER` | BC-01 | `pg-core.identity` | 1 000 000 (H-01) | Durée de vie du compte |
| `DEVICE` | BC-01 | `pg-core.identity` | 1 500 000 actifs (H-01 × H-03) | Jusqu'à révocation, puis 30 jours |
| `CONVERSATION`, `MEMBERSHIP` | BC-02 | `pg-core.conversation` | De l'ordre de 50 000 000 appartenances, pour 50 conversations par utilisateur (paramètre de dimensionnement) | Durée de vie de la conversation |
| `MLS_GROUP`, `KEY_PACKAGE` | BC-05 | `pg-core.mls` | Un groupe par conversation ; quelques KeyPackages d'avance par terminal | KeyPackages jusqu'à consommation ou expiration |
| `MESSAGE` | BC-03 | `pg-messages.messaging`, puis stockage historique S3 | 72 000 000 par jour (H-07) ; dans PostgreSQL, 8 partitions au plus, soit 864 Go par membre (8 × 108 Go, H-10) ; dans le stockage historique, 1 725 Go (75 Go par jour × 23 jours) | 30 jours (H-09) : 7 jours dans PostgreSQL (H-26), jours 8 à 30 dans le stockage historique (DEC-29) |
| `ATTACHMENT` | BC-06 | `pg-core.attachments` | 720 000 par jour (H-17) | 30 jours (H-25), politique propre, indépendante de la rétention des messages ; 24 h si orpheline |
| `DELIVERY_POINTER` | BC-04 | `pg-messages.sync` | Terminaux × conversations, de l'ordre de 75 000 000 lignes | Durée de l'appartenance |
| `READ_POINTER` | BC-04 | `pg-messages.sync` | Utilisateurs × conversations, de l'ordre de 50 000 000 lignes | Durée de l'appartenance |

Le serveur ne stocke aucun contenu en clair. Les seules métadonnées visibles sont celles qu'imposent l'acheminement et le contrôle : conversation, terminal émetteur, `client_msg_id`, format et époque MLS, taille, identifiants des pièces jointes référencées, ainsi que la taille et le type déclarés de ces pièces jointes.

## 2. Identifiants et ordre

### 2.1 Stratégie UUIDv7

| Identifiant | Généré par | Version | Portée d'unicité | Usage |
| --- | --- | --- | --- | --- |
| `msg_id` | `messaging-api`, à l'acceptation | UUIDv7 (RFC 9562) | Globale | Clé primaire, ordre total d'affichage, curseur de synchronisation, pointeurs High-Water Mark |
| `client_msg_id` | Terminal, à la rédaction | UUIDv7 recommandé, UUIDv4 toléré | Terminal émetteur | Valeur de l'en-tête `Idempotency-Key`, clé de l'outbox, déduplication |
| `attachment_id` | `attachments-api` | UUIDv7 | Globale | Référence de pièce jointe dans le message ; clé d'objet S3 combinée à un suffixe aléatoire |
| `conversation_id`, `user_id`, `device_id` | Contexte propriétaire | UUIDv7 | Globale | Clé de partition Kafka (`conversation_id`), canaux Centrifugo |

Disposition d'un `msg_id` : 48 bits d'horodatage Unix en millisecondes, 4 bits de version, 12 bits de compteur, 2 bits de variante, 62 bits aléatoires. Chaque processus `messaging-api` applique la méthode du compteur dédié de la RFC 9562 (§6.2, méthode 1) : le champ de 12 bits est un compteur remis à une valeur aléatoire à chaque milliseconde, ce qui garantit la monotonie stricte des identifiants produits par un même processus jusqu'à 4 096 identifiants par milliseconde. En cas de débordement, le processus attend la milliseconde suivante. Entre processus, l'ordre est celui de la comparaison octet par octet : deux identifiants de la même milliseconde issus de deux processus sont départagés par leurs bits aléatoires. Cet ordre est total et déterministe, ce qui suffit à la fusion côté terminal. L'écart d'horloge entre nœuds est borné à 1 ms (NFR-OBS-03).

L'horodatage d'un `msg_id` sert également d'horodatage d'enregistrement Kafka (`CreateTime`) : c'est sur lui que repose le filigrane de stabilité.

### 2.2 Filigrane de stabilité

Les `msg_id` sont attribués par plusieurs processus avant l'écriture dans Kafka, dont la durée varie. Un message de `msg_id` inférieur peut donc devenir visible après un message de `msg_id` supérieur. Si un terminal avançait son curseur au plus grand `msg_id` reçu, il pourrait manquer définitivement le premier. Le **filigrane de stabilité** `W` est une borne temporelle telle qu'aucun message dont l'horodatage est inférieur à `W` ne peut encore apparaître.

Construction :

1. Le broker refuse tout enregistrement dont l'horodatage précède son horloge de plus de 5 s (`message.timestamp.before.max.ms=5000`, Kafka 3.6 ou ultérieur). Un nouvel essai du producteur conserve l'horodatage d'origine : il est refusé à son tour s'il est trop tardif, et le terminal réémet avec la même `Idempotency-Key`.
2. Un enregistrement ajouté au journal du leader est validé, donc visible des consommateurs, au plus tard `replica.lag.time.max.ms=10000` après son ajout : passé ce délai, le réplica en retard est exclu de l'ISR.
3. Un enregistrement validé après l'instant `t` a donc un horodatage supérieur à `t − Δ`, avec `Δ = 5 s + 10 s = 15 s`.
4. Pour chaque partition `p` du topic `msg`, `messaging-writer` note l'instant `t_p` auquel il a persisté tous les enregistrements jusqu'au high watermark observé lors d'une lecture. Il calcule `W = min_p(t_p) − Δ − ε`, avec `ε = 2 ms` (deux fois l'écart d'horloge maximal), et l'enregistre après chaque lot validé.

Règles d'usage :

- Un message est **stable** si son `msg_id` est strictement inférieur au plus petit UUIDv7 d'horodatage `W`. Les messages stables sont persistés et aucun message antérieur ne peut plus apparaître.
- `GET /v1/sync` ne fait avancer le curseur `next_since_msg_id` que sur des messages stables. Aucun message ne peut donc apparaître sous le curseur d'un terminal (décision actée n° 4).
- Les messages non encore stables sont renvoyés à part, comme **provisoires** : le terminal les affiche, mais son curseur n'avance pas. Ils seront renvoyés comme stables lors d'une synchronisation ultérieure, et le terminal les dédoublonne par `msg_id`.
- Le temps réel n'est pas concerné : Centrifugo diffuse chaque message dès sa consommation. Le filigrane ne retarde que l'avancée du curseur, de 15 s environ.

### DEC-16 — Filigrane de stabilité borné par l'horodatage Kafka

Décision : la stabilité est déduite de deux bornes imposées par la configuration de Kafka (refus des horodatages trop anciens, exclusion des réplicas en retard), et non d'un registre des écritures en cours tenu par les producteurs.

| Axe | Justification |
| --- | --- |
| Latence | Aucun coût sur le chemin d'envoi ; le curseur avance avec 15 s de retard, masqué par la diffusion temps réel et par les messages provisoires. |
| Sécurité | L'invariant ne dépend pas du bon comportement des producteurs : un processus `messaging-api` défaillant ou arrêté en pleine écriture ne peut pas le violer, puisque le broker refuse tout enregistrement tardif. |
| FinOps | Aucun composant supplémentaire ; le chevauchement des synchronisations, limité à 15 s de messages, reste négligeable. |
| Complexité d'implémentation | Calcul local à `messaging-writer` et deux paramètres de configuration ; l'abaissement de `replica.lag.time.max.ms` à 10 s doit être validé contre les pauses de ramasse-miettes des brokers lors des tests de charge. |

Alternative écartée : registre des `msg_id` en cours d'écriture par processus producteur (invariant rompu par l'arrêt brutal d'un processus, coordination supplémentaire sur le chemin critique). Les identifiants sur lesquels repose ce filigrane sont formalisés par [ADR-001](../adr/001-uuidv7-et-idempotence.md).

### 2.3 Déduplication

| Niveau | Mécanisme | Fenêtre | Défaillance couverte |
| --- | --- | --- | --- |
| 1. Voie rapide | Redis : clé (terminal, `client_msg_id`) associée au `msg_id`, écrite après l'acquittement Kafka, durée de vie 24 h | 24 h | Rejeu ordinaire : le terminal reçoit le `msg_id` d'origine (200) |
| 2. Persistance | `messaging-writer` vérifie l'existence du couple (`sender_device_id`, `client_msg_id`) dans les partitions du jour et de la veille avant insertion ; dans un même lot, le dédoublonnage se fait en mémoire | 24 h au moins | Perte de clés Redis : le doublon écrit dans Kafka n'est pas persisté |
| 3. Terminal | Rejeu de l'outbox toujours précédé d'une synchronisation ; règle de convergence ci-dessous | Rétention serveur (H-09) | Rejeu tardif après une longue déconnexion ; doublon déjà diffusé en temps réel |

La vérification de niveau 2 est sans concurrence : toutes les tentatives d'un même message visent la même conversation, donc la même partition Kafka, consommée par une seule instance de `messaging-writer`, dans l'ordre.

Règle de convergence du terminal : lorsque deux messages portent le même couple (`sender_device_id`, `client_msg_id`), le terminal conserve celui que la synchronisation a confirmé comme stable ; à défaut, celui dont le `msg_id` est le plus petit. Une nouvelle tentative intervient au plus tôt après l'expiration d'un délai de réponse, très supérieur à l'écart d'horloge de 1 ms : le doublon reçoit donc un `msg_id` supérieur à l'original, et la règle désigne le même message que celui retenu par `messaging-writer`. Tous les terminaux convergent ainsi vers le même message.

### DEC-18 — Déduplication à trois niveaux et règle de convergence du client

Décision : l'idempotence ne repose sur aucun composant unique. Redis rend le rejeu immédiat, `messaging-writer` garantit l'unicité de ce qui est persisté, et le terminal garantit l'unicité de ce qui est affiché.

| Axe | Justification |
| --- | --- |
| Latence | La voie rapide ne coûte qu'une lecture Redis dans le budget de 5 ms de L4 ; les niveaux 2 et 3 sont hors du chemin critique. |
| Sécurité | La perte de Redis ne crée ni doublon visible ni perte (NFR-RES-02) ; l'unicité est vérifiée par le contexte propriétaire des données. |
| FinOps | Pas de table d'idempotence dédiée à 72 000 000 lignes par jour : la vérification s'appuie sur un index des partitions de messages existantes. |
| Complexité d'implémentation | La règle de convergence est une fonction pure, testable par propriétés ; elle doit être identique dans tous les clients. |

Le choix des identifiants et de l'en-tête `Idempotency-Key` sur lequel repose cette déduplication est formalisé par [ADR-001](../adr/001-uuidv7-et-idempotence.md).

## 3. Stockage serveur

### 3.1 Partitionnement PostgreSQL

| Table | Partitionnement | Clé primaire et index | Maintenance |
| --- | --- | --- | --- |
| `messaging.message` | Par plage de `msg_id`, une partition par jour UTC. Bornes : plus petit UUIDv7 du jour J inclus, plus petit UUIDv7 du jour J+1 exclu | Clé primaire `msg_id` ; index (`conversation_id`, `msg_id`) pour la synchronisation et l'historique ; index (`sender_device_id`, `client_msg_id`) pour la déduplication | Partitions créées 7 jours à l'avance par une tâche planifiée ; à 8 jours, archivage dans le stockage historique selon le protocole du §3.5, puis détachement concurrent et suppression (DEC-29) |
| `sync.delivery_pointer` | Par hachage de `device_id`, 16 partitions | Clé primaire (`device_id`, `conversation_id`) | Mise à jour monotone : la nouvelle valeur est le maximum de l'ancienne et de la valeur reçue |
| `sync.read_pointer` | Par hachage de `user_id`, 16 partitions | Clé primaire (`user_id`, `conversation_id`) | Mise à jour monotone, identique |
| `messaging.stability_watermark` | Aucun (une ligne) | — | Mise à jour par `messaging-writer` après chaque lot |
| `attachments.attachment` | Aucun | Clé primaire `attachment_id` ; index (`state`, `created_at`) pour la purge | Purge horaire des orphelins (§5.3) |

Une partition journalière de `messaging.message` porte 72 Go de données et environ 108 Go avec ses index (H-07, H-08, H-10). `messaging-writer` insère par lots de 500 enregistrements ou toutes les 50 ms, selon la première limite atteinte. Ce rythme maintient le retard de persistance très en deçà de la borne de 15 s du filigrane, tout en amortissant le coût du commit synchrone inter-AZ.

### DEC-17 — Partitionnement des messages par plage journalière de `msg_id`

Décision : la table des messages est partitionnée par plage de `msg_id`, chaque partition couvrant un jour UTC, en tirant parti de l'horodatage porté par l'UUIDv7.

| Axe | Justification |
| --- | --- |
| Latence | Une synchronisation `since_msg_id` n'interroge que les partitions postérieures au curseur, en général une ou deux. |
| Sécurité | Les messages quittent PostgreSQL par partitions entières, après archivage vérifié (DEC-29), et la rétention (H-09, NFR-PRIV-02) s'applique par expiration d'objets journaliers entiers : aucune ligne expirée ne subsiste par oubli d'une purge ligne à ligne. |
| FinOps | La suppression d'une partition ne génère ni volume de WAL ni travail de nettoyage, contrairement à 72 000 000 suppressions unitaires par jour. |
| Complexité d'implémentation | Les contraintes d'unicité d'une table partitionnée doivent inclure la clé de partition : l'unicité du couple (`sender_device_id`, `client_msg_id`) est donc assurée par `messaging-writer` (DEC-18), non par la base. Le plan d'exécution de la synchronisation est validé pour les profils extrêmes (1 000 conversations, absence de 7 jours). |

### 3.2 Vue de synchronisation

`sync-api` (BC-04) lit les messages possédés par BC-03 à travers une vue en lecture seule, `messaging.sync_feed`, et lit la ligne `messaging.stability_watermark`. La vue n'expose que les colonnes nécessaires à la synchronisation ; elle est versionnée et soumise aux mêmes règles de compatibilité qu'une API. `sync-api` l'interroge sur les réplicas de `pg-messages`. La lecture du filigrane et celle des messages ont lieu dans la même transaction, sur le même nœud, ce qui garantit leur cohérence. Pour un curseur antérieur à la frontière historique, lue dans la même transaction, `sync-api` lit le stockage historique (§3.5, DEC-29) ; la vue reste son seul accès à la base de BC-03.

### DEC-22 — Synchronisation servie par les réplicas à travers une vue publiée

Décision : la synchronisation lit une vue publiée par BC-03 sur les réplicas PostgreSQL. C'est la seule exception à la règle qui interdit à un contexte de lire la base d'un autre (DEC-01). Le réveil des requêtes de long-polling repose sur la consommation du topic `msg` par chaque instance de `sync-api`, dans un groupe de consommateurs propre à l'instance.

| Axe | Justification |
| --- | --- |
| Latence | Une API interne ajouterait un saut et une sérialisation sur le chemin de NFR-PERF-05 (p99 < 100 ms) ; le réveil par Kafka renvoie au terminal en long-polling le message, comme provisoire, dès sa consommation. |
| Sécurité | Rôle PostgreSQL dédié, limité à la vue, à la ligne du filigrane et à celle de la frontière historique, sur les réplicas uniquement ; aucun droit d'écriture. Rôle IAM en lecture seule sur le stockage historique. |
| FinOps | Les réplicas synchrones, déjà payés pour la résilience, absorbent la charge de lecture : aucune instance supplémentaire n'est nécessaire. |
| Complexité d'implémentation | La vue est un contrat à versionner. Chaque instance de `sync-api` consomme l'intégralité de `msg` (5 000 msg/s au nominal), un volume modeste pour un processus Node.js qui ne fait que filtrer par appartenance. |

### 3.3 Topics Kafka

| Paramètre | `msg` | `read_pointers` |
| --- | --- | --- |
| Messages événementiels | `NewMessage` | `DeliveryAck`, `ReadPointer` |
| Producteur | `messaging-api` | `sync-api` |
| Groupes de consommateurs | `messaging-writer`, `fanout-worker`, `push-worker`, `attachments-api`, une instance de `sync-api` par groupe | `fanout-worker` |
| Clé de partition | `conversation_id` | `conversation_id` |
| Partitions | 48 | 48 |
| Réplication | Facteur 3, `min.insync.replicas=2` | Facteur 3, `min.insync.replicas=2` |
| Rétention | 7 jours (H-11), suppression à échéance | 7 jours (H-11), suppression à échéance |
| Taille maximale d'un enregistrement | Chiffré MLS de 64 Kio pour un message applicatif, de 1 Mio pour un message de gestion de groupe (Commit, Welcome), avant encodage base64url ; `max.message.bytes` de 1,5 Mio, qui couvre les 1 398 102 caractères encodés et les métadonnées | 4 Kio, contrôlés par le producteur |
| Horodatage | `CreateTime` égal à l'horodatage du `msg_id` ; borne de 5 s (DEC-16) | `CreateTime` ; borne de 5 s |
| En-têtes | `traceparent` (W3C), version du schéma | `traceparent` (W3C), version du schéma |

Charge utile logique :

| Événement | Champs |
| --- | --- |
| `NewMessage` | `msg_id`, `client_msg_id`, `conversation_id`, `sender_user_id`, `sender_device_id`, `wire_format`, `mls_epoch`, `ciphertext`, `attachment_ids` |
| `DeliveryAck` | `conversation_id`, `user_id`, `device_id`, `last_delivered_msg_id` |
| `ReadPointer` | `conversation_id`, `user_id`, `device_id` d'origine, `last_read_msg_id` |
| `StatusUpdate` (Centrifugo uniquement, produit par `fanout-worker` ou `attachments-api`) | `conversation_id`, `user_id`, nature (`delivered`, `read` ou durabilité d'une pièce jointe), `msg_id` ou `attachment_id` |

La limite de 1 Mio des messages de gestion de groupe couvre l'arbre de ratchet d'un groupe de 500 membres transmis dans un Welcome. Les messages applicatifs sont bornés à 64 Kio : un contenu plus volumineux passe par une pièce jointe.

Les Commits MLS d'un même groupe sont sérialisés par `messaging-api` au moyen d'une comparaison-échange sur l'époque du groupe, auprès de `mls-directory` : un seul Commit est accepté par époque, le second reçoit une réponse 409. Les messages applicatifs ne sont pas sérialisés ; chaque terminal les déchiffre avec la clé de l'époque qu'ils portent.

### DEC-19 — 48 partitions par topic, fixées à la création

Décision : `msg` et `read_pointers` ont chacun 48 partitions, et ce nombre n'est jamais augmenté.

| Axe | Justification |
| --- | --- |
| Latence | La capacité installée de 7 500 msg/s (H-06), rapportée à un débit de 250 msg/s par partition et par consommateur Node.js (paramètre à mesurer en phase 2), exige 30 partitions. 48 laisse 60 % de marge, se divise par 1, 2, 3, 4, 6, 8, 12, 16 et 24 pour répartir uniformément les réplicas KEDA, et absorbe les 22 500 enregistrements/s de `read_pointers` (20 000 remises par seconde, H-14, et 2 500 avancées de pointeur de lecture par seconde, tableau 2.1 de [01](01-cadrage-et-nfr.md)), plus légers à traiter. |
| Sécurité | Sans objet. |
| FinOps | 96 partitions, répliquées 3 fois, restent très en deçà des limites d'un cluster de 3 brokers. |
| Complexité d'implémentation | Augmenter le nombre de partitions modifierait l'affectation des conversations aux partitions et romprait l'ordre par conversation : le nombre est donc dimensionné une fois pour toutes. Au-delà de la marge, un nouveau topic serait créé avec migration planifiée. |

### 3.4 Autorisation par objet de la synchronisation et présence de `device_id`

`GET /v1/sync` ne reçoit aucun identifiant d'objet, mais renvoie des objets de plusieurs conversations : messages stables, messages provisoires, pointeurs de remise et de lecture. Un contrôle d'accès global à la route ne suffit donc pas (OWASP API1). L'autorisation est vérifiée sur chaque objet renvoyé, par `sync-api`, au moment où la réponse est construite.

| Étape | Règle |
| --- | --- |
| Périmètre d'appartenance | `sync-api` obtient l'ensemble des appartenances de l'utilisateur du jeton : pour chaque conversation, la date d'entrée et, le cas échéant, la date de sortie, ainsi que le point d'entrée du terminal du jeton dans le groupe MLS. Source : cache Redis alimenté par `conversation-api`, ou `conversation-api` directement si le cache est indisponible (FM-01). |
| Filtrage en base | La requête sur `messaging.sync_feed`, ou la lecture des segments du stockage historique (§3.5), est restreinte aux conversations du périmètre et, pour chacune, aux `msg_id` compris entre le point d'entrée du terminal et la date de sortie éventuelle. Les pointeurs sont restreints aux mêmes conversations. |
| Contrôle avant sérialisation | Chaque objet lu, message ou pointeur, est revérifié contre le périmètre avant d'entrer dans la réponse ; un objet hors périmètre est écarté et compté par une métrique d'alerte, car il révèle un défaut du filtrage. Les messages provisoires, issus de la consommation du topic `msg` et non de la base, passent par le même contrôle. |
| Indisponibilité | Si le périmètre ne peut être établi, ni par le cache ni par `conversation-api`, `sync-api` répond `503` avec `Retry-After`. Une réponse n'est jamais servie sans filtrage, ni à partir d'un périmètre partiel. |
| Membre retiré | Les messages postérieurs à la sortie ne sont plus renvoyés ; les pointeurs de la conversation non plus. Le terminal conserve ce qu'il a déjà reçu, chiffré dans son stockage local. |

Le champ `device_id` des schémas communs `DeliveryAck` et `ReadPointer` est facultatif. Les deux schémas restent uniques et partagés par le contrat REST et le contrat événementiel ; c'est le contexte de diffusion qui détermine la présence du champ.

| Contexte | `DeliveryAck.device_id` | `ReadPointer.device_id` |
| --- | --- | --- |
| Topic `read_pointers` (interne au cluster) | Présent : pointeur tenu par terminal | Présent : terminal d'origine |
| Canal `personal:#{user_id}` | Sans objet : aucun `DeliveryAck` n'y est publié | Présent : le terminal d'origine reconnaît l'écho de sa propre mise à jour |
| `GET /v1/sync`, pointeurs de l'utilisateur du jeton | Présent : un pointeur par terminal de l'utilisateur | Présent : terminal d'origine |
| `GET /v1/sync`, pointeurs des autres membres | Absent : un seul pointeur par utilisateur, égal au maximum des pointeurs de ses terminaux | Absent |

Règles de présence :

- L'absence de `device_id` signifie uniquement que l'information n'est pas divulguée dans ce contexte. Elle ne signifie ni que le terminal est inconnu, ni qu'il a été supprimé ou révoqué, et aucun consommateur ne doit l'interpréter ainsi.
- La valeur `null` n'est jamais utilisée pour représenter cette situation ; le schéma la refuse d'ailleurs, `device_id` étant de type chaîne. Le champ est soit présent avec un identifiant valide, soit absent.
- La protection est appliquée par le serveur lors de la construction de la réponse : `sync-api` construit chaque pointeur à partir d'une liste explicite des champs autorisés pour le contexte, et non en retirant des champs d'un objet complet. Il n'appartient pas au client de masquer le champ, et un client modifié n'obtient pas davantage d'information.
- Raison : l'identifiant de terminal d'un autre membre renseignerait sur le nombre et l'activité de ses terminaux, information sans utilité pour l'affichage des statuts (OWASP API3).
- Vérification : tests de contrat sur les quatre contextes ci-dessus, qui échouent si un pointeur d'un autre membre porte `device_id` ou si un champ porte la valeur `null` ; test d'autorisation qui injecte en base un message et un pointeur d'une conversation hors périmètre et vérifie qu'ils n'apparaissent dans aucune page.

### 3.5 Stockage historique des messages

PostgreSQL ne conserve que la fenêtre opérationnelle des 7 derniers jours (H-26). Les messages des jours 8 à 30 de la rétention serveur (H-09) résident dans un stockage historique sur S3, que la synchronisation lit sans jamais y écrire. Ce découpage met en œuvre le levier O-HIST retenu au prompt 6 ([04](04-securite-mitre-finops.md), §5.7). Il ne modifie ni la durée de rétention, ni les contrats `api/`.

| Élément | Règle |
| --- | --- |
| Fenêtre opérationnelle | Partitions journalières des 7 derniers jours dans `pg-messages`, plus la partition du jour en cours d'archivage, soit 8 partitions au plus en régime établi. |
| Compartiment | Compartiment dédié en région primaire, répliqué à Francfort par la réplication inter-régions avec S3 Replication Time Control. Chiffrement SSE-KMS par une clé multirégionale propre à cet usage, versionnement activé (condition de la réplication), accès public bloqué. |
| Format | Pour chaque jour, 256 objets, un par compartiment de hachage de `conversation_id`, soit environ 290 Mo par objet (75 Go par jour / 256). Dans chaque objet, les messages sont groupés par conversation et triés par `msg_id` ; un index final donne, pour chaque conversation, la position, la longueur, le nombre de messages et les `msg_id` extrêmes de son segment. Un manifeste par jour liste les objets, leurs empreintes SHA-256, leurs nombres de messages et l'empreinte globale du jour. Les champs exportés sont ceux de la vue `messaging.sync_feed`, à l'identique. |
| Écriture | Par `history-archiver` (BC-03) seul, en écriture conditionnelle qui refuse l'écrasement d'un objet existant (F-40). Aucune identité ne détient de droit de suppression : seule la règle de cycle de vie supprime (FX-11). |
| Lecture | Par `sync-api` seul, en lecture limitée au préfixe des objets, par le point de terminaison VPC (F-41). L'index d'un objet est lu une fois par lecture partielle puis conservé en mémoire, l'objet étant immuable ; les segments des conversations du périmètre sont lus par lectures partielles parallèles, au plus 32 simultanées par requête. |
| Rétention | Règle de cycle de vie qui expire les objets d'un jour 23 jours après leur création, soit au 31e jour de leur contenu (H-09 et un jour de marge, comme les partitions PostgreSQL jusqu'au prompt 5) ; versions non courantes expirées après 1 jour ; règle identique sur la réplique de Francfort. |
| Frontière | La ligne `messaging.history_boundary` porte le plus petit `msg_id` servi par PostgreSQL. `sync-api` la lit dans la même transaction que le filigrane (§3.2) : un curseur antérieur à la frontière est servi par le stockage historique, les autres par la vue. La frontière n'avance qu'à l'issue du protocole d'archivage. |

Protocole d'archivage, exécuté chaque jour pour la partition du jour J−8 :

| Étape | Contrôle | Condition pour poursuivre |
| --- | --- | --- |
| 1. Gel | Âgée de 8 jours, la partition est hors de la rétention de Kafka (7 jours, H-11) : aucun rejeu ne peut plus y écrire. Elle est passée en lecture seule (retrait du droit d'insertion de `messaging-writer` et déclencheur de refus). Tous ses messages sont stables, le filigrane ayant au plus 15 s de retard (DEC-16). | Gel confirmé |
| 2. Empreinte source | Sur un réplica, dans une transaction en lecture répétable : nombre de messages, `msg_id` extrêmes, empreinte SHA-256 de la suite, ordonnée par `msg_id`, des couples formés du `msg_id` et de l'empreinte SHA-256 de la ligne exportée. | Empreinte inscrite au journal d'archivage |
| 3. Export | Objets et manifeste téléversés en plusieurs parties, avec une somme de contrôle SHA-256 vérifiée par S3 à la réception de chaque partie et de l'objet complet. | Tous les objets acceptés par S3 |
| 4. Vérification indépendante | Un processus distinct de l'export relit tous les objets depuis S3, recalcule le nombre de messages et l'empreinte, et les compare à l'étape 2. Il compare en outre octet à octet 1 000 messages tirés au hasard avec les lignes de la partition. | Égalité stricte du nombre et de l'empreinte ; 0 écart sur l'échantillon |
| 5. Réplication | Statut de réplication terminé pour chaque objet et pour le manifeste ; sommes de contrôle des répliques de Francfort relues et identiques. | 100 % des objets répliqués et conformes |
| 6. Bascule de lecture | Avancée de `messaging.history_boundary` au début du jour J−7, puis attente de 120 s, supérieure à la durée maximale d'une requête de synchronisation (`wait_seconds` ≤ 30 s) et à la durée de cache de la frontière dans `sync-api` (60 s). | Aucun accès à la partition pendant l'attente |
| 7. Suppression | Détachement concurrent de la partition, puis suppression ; événement d'archivage scellé dans le journal d'audit (manifeste, empreinte, horodatages des étapes). | — |

Si une étape échoue, la partition reste dans PostgreSQL et la frontière n'avance pas : l'échec est signalé et l'archivage est rejoué au cycle suivant. Aucune donnée source n'est supprimée sans que les étapes 1 à 5 aient réussi (NFR-RES-11). Chaque jour de retard ajoute une partition de 96 à 108 Go selon le facteur d'index (O-IDX) ; les seuils d'occupation de 70, 75 et 80 % (A1) déclenchent alors l'alerte, puis l'extension à chaud du volume (FM-16).

Service de la synchronisation par le stockage historique :

| Sujet | Règle |
| --- | --- |
| Contrat | `GET /v1/sync` est inchangé : mêmes paramètres, même schéma de réponse, même ordre par `msg_id`, même pagination par `next_since_msg_id` et `has_more`, mêmes codes (`410` au-delà de la rétention, `503` avec `Retry-After` si le stockage historique est indisponible). Une page servie par le stockage historique s'arrête à la frontière, avec `has_more` vrai ; la page suivante est servie par la vue. |
| Autorisation | Périmètre d'appartenance, point d'entrée du terminal et date de sortie du §3.4 appliqués à l'identique, avec le même contrôle de chaque objet avant sérialisation : la source n'est qu'un paramètre du module de lecture. |
| Contenu | Uniquement des messages stables. Aucun message provisoire ni aucun pointeur n'est lu dans le stockage historique : les pointeurs restent dans `pg-messages`. |
| Latence | p99 < 500 ms par page pour une requête dont le curseur précède la frontière (NFR-PERF-09). NFR-PERF-05 (p99 < 100 ms) s'applique à toutes les autres requêtes : l'exemption ne couvre que les curseurs de plus de 7 jours. |
| Ordre et complétude | Entre les étapes 5 et 7, le jour archivé est présent dans les deux sources, et la frontière n'avance qu'après vérification : aucun message ne manque et aucun n'apparaît sous le curseur d'un terminal (NFR-RES-03). |

### DEC-29 — Fenêtre opérationnelle de 7 jours dans PostgreSQL, stockage historique sur S3 au-delà

Décision : `pg-messages` ne conserve que les 7 derniers jours de messages. Les jours 8 à 30 sont archivés chaque jour sur S3 par `history-archiver`, selon un protocole qui vérifie l'intégrité et la réplication de l'export avant toute suppression de la partition source, puis servis par `sync-api` sans modification des contrats.

| Axe | Justification |
| --- | --- |
| Latence | Les requêtes soumises à NFR-PERF-05 ne lisent que PostgreSQL, dont le volume de messages est divisé par près de 4 (8 partitions au lieu de 31). Seules les synchronisations de terminaux absents depuis plus de 7 jours lisent S3, avec un objectif propre de 500 ms au p99 par page : l'exemption de NFR-PERF-05 est limitée à ces requêtes (arbitrage du prompt 6). |
| Sécurité | Contenus MLS déjà chiffrés, chiffrés au repos par SSE-KMS ; écriture conditionnelle sans écrasement, aucun droit de suppression ; autorisation par objet inchangée ; expiration à 31 jours par cycle de vie, contrôlée chaque jour (NFR-PRIV-02) ; chaque archivage est tracé dans le journal d'audit. |
| FinOps | −1 470 € par mois (O-HIST, §5.7 de [04](04-securite-mitre-finops.md)) : volumes `pg-messages` de 1 150 Go par membre au lieu de 4 850 Go, sauvegardes et volumes du pilot light réduits d'autant, pour 1 725 Go stockés sur S3 et répliqués. |
| Complexité d'implémentation | Un composant à écrire et à exploiter (`history-archiver`) et son protocole d'intégrité en 7 étapes ; un second chemin de lecture dans `sync-api`, couvert par un test d'équivalence entre les deux sources ; une frontière à faire avancer de façon sûre. |

Alternatives écartées : conservation des 30 jours dans PostgreSQL (scénario S0, au-dessus du budget) ; réduction de la rétention à 21 jours (P1, refusée provisoirement, PO-01) ; export vers un format en colonnes interrogé par un moteur de requêtes sur S3 (latence de l'ordre de la seconde par requête, incompatible avec l'objectif de 500 ms) ; suppression de la partition dès la fin de l'export, sans vérification ni réplication confirmée (risque de perte non détectée, contraire à NFR-RES-11).

## 4. Stockage local chiffré

### 4.1 Hiérarchie de clés

```mermaid
flowchart TB
    PRF["Secret dérivé d'une passkey<br/>extension WebAuthn PRF, mode renforcé optionnel"]
    KDEV["K_dev<br/>AES-KW 256 bits, non extractible"]
    KSTORE["K_store par magasin<br/>AES-GCM 256 bits"]
    KIDX["K_index<br/>HMAC-SHA-256"]
    REC["Enregistrements chiffrés<br/>IV de 96 bits, AAD liée au magasin et à la clé"]
    TAG["Index aveuglés<br/>conv_tag"]
    MLS["État MLS du terminal"]
    KC["Clés de contenu des pièces jointes<br/>dans les enregistrements de messages"]
    DPOP["Clé DPoP<br/>ECDSA P-256, non extractible, hors hiérarchie"]

    PRF -.->|"enveloppe K_dev"| KDEV
    KDEV -->|"AES-KW"| KSTORE
    KDEV -->|"AES-KW"| KIDX
    KSTORE --> REC
    KIDX --> TAG
    REC --> MLS
    REC --> KC
```

| Clé | Génération et conservation | Rôle |
| --- | --- | --- |
| `K_dev` | Générée par la WebCrypto API à l'enrôlement du terminal, non extractible, conservée telle quelle dans le magasin `keys` | Clé racine : enveloppe toutes les autres clés |
| `K_store` | Une par magasin d'objets, générée extractible pour pouvoir être enveloppée, conservée enveloppée par `K_dev`, désenveloppée en mémoire en mode non extractible | Chiffrement AES-256-GCM des enregistrements |
| `K_index` | Générée, enveloppée et désenveloppée de la même façon | Calcul des index aveuglés |
| Clé DPoP | Paire ECDSA P-256 non extractible, conservée dans `keys` | Preuves DPoP ; hors hiérarchie, car elle doit rester utilisable pour s'authentifier avant tout déchiffrement |

En mode renforcé, `K_dev` est elle-même enveloppée par une clé dérivée, par HKDF, du secret que renvoie l'extension PRF de WebAuthn : l'ouverture du stockage exige alors un geste de l'utilisateur sur son authentificateur, y compris hors ligne. Le mode par défaut repose sur le seul caractère non extractible de `K_dev`.

Chaque `K_store` est renouvelée après 2³⁰ chiffrements ou une fois par an. Cette limite reste très inférieure à la borne de 2³² invocations par clé avec IV aléatoires recommandée par NIST SP 800-38D. Les enregistrements sont rechiffrés progressivement, à la lecture.

À la déconnexion ou à la révocation du terminal, `K_dev` et la clé DPoP sont supprimées en premier, ce qui rend les données illisibles, puis la base est supprimée.

### 4.2 Magasins et format des enregistrements

| Magasin | Clé primaire | Index en clair | Contenu chiffré |
| --- | --- | --- | --- |
| `keys` | Identifiant de clé | — | Aucun : objets `CryptoKey` non extractibles et clés enveloppées |
| `messages` | `msg_id` | [`conv_tag`, `msg_id`] | Contenu déchiffré du message MLS (texte, références et clés de pièces jointes), `client_msg_id`, `sender_device_id`, statut stable ou provisoire |
| `conversations` | `conv_tag` | — | Métadonnées, membres, pointeurs connus |
| `outbox` | `client_msg_id` | `state` | Contenu à envoyer, chiffré MLS mis en cache, pièces jointes associées, nombre de tentatives, `msg_id` une fois connu |
| `mls_state` | Étiquette aveuglée du groupe | — | État MLS sérialisé de chaque groupe |
| `attachments` | `attachment_id` | `state` | Chiffré de la pièce jointe (déjà chiffré par sa clé de contenu) en attente de téléversement ou en cache |
| `sync_state` | Valeur unique | — | `next_since_msg_id`, dernière borne de stabilité, positions de reprise Centrifugo |

Format d'un enregistrement chiffré :

```json
{
  "id": "0193b5e2-7c4a-7d10-9f3e-2b8c1a4d5e6f",
  "conv_tag": "base64url(HMAC-SHA-256(K_index, conversation_id))",
  "v": 1,
  "kid": "messages-3",
  "iv": "base64url(12 octets aléatoires)",
  "ct": "base64url(AES-256-GCM(K_store, enregistrement sérialisé))"
}
```

La donnée authentifiée additionnelle (AAD) de chaque chiffrement est la concaténation du nom du magasin, de la clé primaire et de la version de schéma `v`. Un chiffré déplacé vers une autre clé ou un autre magasin échoue au déchiffrement. Les `msg_id` restent en clair, car ils servent à l'ordre et à la fusion. Ils révèlent les horodatages des messages à qui accède aux fichiers du profil : ce risque est accepté. Les `conversation_id` ne sont jamais stockés en clair dans un index.

### DEC-20 — Hiérarchie de clés du stockage local

Décision : le stockage local repose sur une racine `K_dev` non extractible, des clés par magasin enveloppées et des index aveuglés par HMAC. La racine peut être protégée par l'extension PRF de WebAuthn en mode renforcé.

| Axe | Justification |
| --- | --- |
| Latence | Une seule opération de désenveloppement par magasin à l'ouverture ; ensuite, un chiffrement AES-GCM par enregistrement, accéléré par le matériel. |
| Sécurité | Aucune clé de données n'est jamais présente en clair sur le disque ; la suppression de `K_dev` suffit à l'effacement cryptographique ; l'AAD empêche la permutation d'enregistrements ; le mode renforcé protège contre la lecture des fichiers d'un profil non verrouillé. |
| FinOps | Aucun coût serveur : le stockage local est entièrement géré par le terminal. |
| Complexité d'implémentation | Les primitives (AES-KW, AES-GCM, HMAC, ECDSA) sont disponibles dans la WebCrypto API de tous les navigateurs de NFR-COMP-01 ; l'extension PRF n'est pas universelle, d'où son caractère optionnel. |

## 5. Cinématiques critiques

### 5.1 Flux nominal : envoi, diffusion, remise et lecture

```mermaid
sequenceDiagram
    autonumber
    participant TE as Terminal émetteur
    participant ENV as Envoy edge
    participant OPA as OPA
    participant MSG as messaging-api
    participant RED as Redis
    participant KAF as Kafka
    participant WRT as messaging-writer
    participant PG as PostgreSQL
    participant FAN as fanout-worker
    participant CEN as Centrifugo
    participant TD as Terminal destinataire
    participant SYN as sync-api

    Note over TE: Rédaction, inscription dans l'outbox IndexedDB<br/>client_msg_id UUIDv7, chiffrement MLS dans le Web Worker
    TE->>ENV: POST /v1/messages, Idempotency-Key, Authorization DPoP, traceparent
    Note over ENV: Terminaison TLS 1.3, WAF Coraza, limitation de débit
    ENV->>OPA: ext_authz : jeton, preuve DPoP, terminal, portée
    OPA-->>ENV: autorisé
    ENV->>MSG: requête transmise en mTLS SPIFFE
    MSG->>RED: lecture de la clé d'idempotence
    alt Clé connue (rejeu)
        RED-->>MSG: msg_id d'origine
        MSG-->>ENV: 200, msg_id d'origine
    else Clé inconnue
        MSG->>MSG: appartenance, taille, époque MLS, attribution du msg_id UUIDv7
        MSG->>KAF: production sur msg, clé conversation_id, acks=all
        KAF-->>MSG: acquittement après écriture dans 2 AZ au moins
        MSG->>RED: écriture de la clé d'idempotence, 24 h
        MSG-->>ENV: 201, msg_id
    end
    ENV-->>TE: réponse avec en-têtes RateLimit
    Note over TE: Outbox : entrée acquittée, msg_id associé
    par Diffusion temps réel
        KAF->>FAN: consommation par lot
        FAN->>CEN: publication NewMessage sur conversation:{conversation_id}
        CEN-->>TD: trame NewMessage sur WebSocket
        CEN-->>TE: trame NewMessage, confirmation et autres terminaux
    and Persistance par lots
        KAF->>WRT: consommation par lot
        WRT->>PG: déduplication et insertion du lot, commit synchrone
        PG-->>WRT: validation
        WRT->>KAF: validation des positions
        WRT->>PG: mise à jour du filigrane de stabilité
    end
    Note over TD: Déchiffrement MLS dans le Web Worker, écriture IndexedDB, rendu
    TD->>ENV: POST /v1/delivery-acks, couples conversation_id et last_delivered_msg_id
    ENV->>SYN: requête autorisée par OPA, transmise en mTLS
    SYN->>KAF: production DeliveryAck sur read_pointers
    SYN-->>TD: 202
    KAF->>FAN: consommation DeliveryAck
    FAN->>PG: pointeur de remise du terminal, mise à jour monotone
    FAN->>CEN: StatusUpdate remis sur conversation:{conversation_id}
    CEN-->>TE: StatusUpdate remis
    TD->>ENV: PUT /v1/conversations/{conversation_id}/read-pointer, last_read_msg_id
    ENV->>SYN: requête autorisée par OPA, transmise en mTLS
    SYN->>KAF: production ReadPointer sur read_pointers
    SYN-->>TD: 202
    KAF->>FAN: consommation ReadPointer
    FAN->>PG: pointeur de lecture de l'utilisateur, mise à jour monotone
    FAN->>CEN: StatusUpdate lu sur conversation:{conversation_id}
    FAN->>CEN: ReadPointer sur personal:#35;{user_id}
    CEN-->>TE: StatusUpdate lu
```

Règles associées :

- Les accusés de remise sont regroupés par terminal sur une fenêtre de 2 s, à raison de 100 couples au plus par requête (§3.4 de [CLAUDE.md](../CLAUDE.md)). Le pointeur de lecture est envoyé à l'affichage effectif de la conversation, au plus une fois par seconde et par conversation.
- `sync-api` refuse un pointeur dont l'horodatage est postérieur à l'horloge serveur de plus de 1 s, ainsi qu'un pointeur portant sur une conversation dont l'utilisateur n'est pas membre. Un pointeur inférieur à la valeur stockée est accepté mais sans effet, la mise à jour étant monotone.
- `fanout-worker` met à jour le pointeur en base avant de publier le `StatusUpdate` correspondant : un terminal qui reçoit l'événement retrouve la même valeur par `GET /v1/sync`.
- Agrégation : le statut « remis » d'un utilisateur vaut le maximum des pointeurs de remise de ses terminaux ; il est calculé par le serveur, qui ne diffuse aux autres membres qu'un pointeur par utilisateur, sans identifiant de terminal (§3.4). Dans un groupe, « lu par tous » vaut le minimum des pointeurs de lecture des membres, calculé par les terminaux à partir des pointeurs reçus (500 valeurs au plus). Aucun de ces agrégats n'est stocké par message (décision actée n° 8).

### 5.2 Reconnexion offline-first

```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisateur
    participant UI as Interface React
    participant SE as Sync Engine
    participant IDB as IndexedDB chiffré
    participant ENV as Envoy edge
    participant CEN as Centrifugo
    participant SYN as sync-api
    participant MSG as messaging-api
    participant HIS as Stockage historique S3

    Note over SE: Réseau indisponible
    U->>UI: rédaction d'un message
    UI->>SE: demande d'envoi
    SE->>IDB: entrée d'outbox en attente, client_msg_id UUIDv7
    SE-->>UI: affichage local, statut en attente
    loop Tentative n tant que le réseau est indisponible
        SE->>SE: attente aléatoire entre 0 et min(30 s, 1 s x 2^n)
        SE->>ENV: sonde de connectivité
    end
    ENV-->>SE: réseau disponible
    opt Jeton d'accès expiré
        SE->>ENV: rafraîchissement du jeton avec preuve DPoP
        ENV-->>SE: nouveau jeton d'accès lié au terminal
    end
    SE->>ENV: POST /v1/realtime/tokens avec preuve DPoP
    ENV->>SYN: requête autorisée
    SYN-->>SE: jeton de connexion à usage unique, 300 s
    SE->>CEN: connexion WebSocket, jeton dans les données de connexion, demande de reprise
    CEN->>SYN: proxy de connexion : signature, statut du terminal, versions, jti
    SYN-->>CEN: utilisateur, échéance de 300 s, canaux personal:#35;{user_id} et conversation:{conversation_id} souscrits côté serveur
    alt Reprise possible dans l'historique de 120 s
        CEN-->>SE: publications manquées
    else Reprise impossible
        CEN-->>SE: reprise refusée
    end
    loop Tant que has_more est vrai
        SE->>ENV: GET /v1/sync?since_msg_id=curseur&limit=100&wait_seconds=0
        ENV->>SYN: requête autorisée
        alt Curseur antérieur à la frontière historique (plus de 7 jours)
            SYN->>HIS: lectures partielles des segments du périmètre
            HIS-->>SYN: messages stables archivés, page arrêtée à la frontière
        else Curseur postérieur à la frontière
            SYN->>SYN: lecture de messaging.sync_feed sur un réplica
        end
        SYN-->>SE: messages stables, messages provisoires, pointeurs, next_since_msg_id, has_more
        SE->>SE: application des Commits MLS par époque, déchiffrement
        SE->>IDB: fusion ordonnée par msg_id, convergence des doublons, avancée du curseur
        SE->>IDB: purge des entrées d'outbox confirmées par un message stable
    end
    loop Entrées d'outbox restantes, par client_msg_id croissant
        SE->>ENV: POST /v1/messages avec la même Idempotency-Key
        ENV->>MSG: requête autorisée
        alt Message déjà accepté
            MSG-->>SE: 200, msg_id d'origine
        else Message nouveau
            MSG-->>SE: 201, msg_id
        else Époque MLS obsolète
            MSG-->>SE: 409, ProblemDetails
            SE->>SE: application des Commits, nouveau chiffrement, même Idempotency-Key
        end
        SE->>IDB: entrée acquittée, msg_id associé
    end
    Note over SE,IDB: Purge à la confirmation stable suivante, sans effet si déjà faite
    SE->>ENV: POST /v1/delivery-acks et PUT read-pointer regroupés
    SE-->>UI: état synchronisé
```

Règles associées :

- Attente avant nouvelle tentative : gigue complète, valeur aléatoire uniforme entre 0 et `min(30 s, 1 s × 2^n)`, `n` étant le rang de la tentative ; un `Retry-After` reçu prévaut.
- Synchronisation avant rejeu : une entrée d'outbox dont le `client_msg_id` figure parmi les messages stables reçus est purgée ; une entrée qui figure parmi les messages provisoires est marquée acquittée et n'est pas rejouée. Seules les autres entrées sont rejouées. C'est ce qui garantit l'absence de doublon au-delà de la fenêtre de 24 h de la voie rapide (DEC-18).
- Fusion déterministe : les messages sont insérés par `msg_id` (une insertion répétée est sans effet), les doublons sont résolus par la règle de convergence, et l'affichage est trié par `msg_id`. Le traitement MLS suit l'ordre des époques : les Commits d'un groupe sont appliqués par époque croissante avant le déchiffrement des messages de l'époque suivante.
- Chiffrement de l'outbox : le contenu est conservé chiffré au repos par `K_store`. Le chiffré MLS est calculé à la première tentative puis réutilisé ; il n'est recalculé qu'après un refus pour époque obsolète, sous la même `Idempotency-Key`, puisqu'aucun message n'a alors été accepté.
- Purge idempotente : l'entrée d'outbox est supprimée lorsque le message correspondant apparaît comme stable ; une suppression répétée est sans effet. Un message perdu dans la fenêtre de RPO régional (≤ 1 s) n'a jamais été confirmé comme stable : il est donc rejoué par l'outbox de l'émetteur après la bascule.

### 5.3 Cycle de vie d'une pièce jointe

```mermaid
sequenceDiagram
    autonumber
    participant TE as Terminal émetteur
    participant ENV as Envoy edge
    participant ATT as attachments-api
    participant CONV as conversation-api
    participant S3 as S3
    participant MSG as messaging-api
    participant KAF as Kafka
    participant CEN as Centrifugo
    participant TD as Terminal destinataire
    participant JAN as attachments-janitor

    TE->>TE: clé de contenu AES-256-GCM aléatoire, chiffrement par blocs de 64 Kio, SHA-256 du chiffré
    TE->>TE: copie chiffrée et clé de contenu dans IndexedDB, état à téléverser
    TE->>ENV: POST /v1/attachments/presigned-url : conversation_id, taille, type, SHA-256
    ENV->>ATT: requête autorisée par OPA, transmise en mTLS
    ATT->>ATT: contrôle de la taille déclarée (100 Mio au plus) et du type déclaré
    ATT->>CONV: appartenance du demandeur à la conversation
    CONV-->>ATT: membre
    ATT->>ATT: attachment_id, état pending, URL PUT signée valable 300 s
    ATT-->>TE: 201, attachment_id, URL, en-têtes imposés
    TE->>S3: PUT du chiffré, en direct
    S3-->>TE: 200
    S3-)ATT: notification de création de l'objet
    ATT->>ATT: contrôle de la taille réelle, état uploaded
    TE->>TE: message MLS portant attachment_id, clé de contenu et SHA-256
    TE->>ENV: POST /v1/messages, Idempotency-Key, attachment_ids
    ENV->>MSG: requête autorisée
    MSG->>ATT: état des pièces jointes référencées
    alt Présentes, complètes, même conversation, même émetteur
        ATT-->>MSG: uploaded
        MSG->>KAF: production sur msg, acks=all
        MSG-->>TE: 201, msg_id
    else Absente, incomplète ou étrangère à la conversation
        ATT-->>MSG: refus
        MSG-->>TE: 409, ProblemDetails, message conservé dans l'outbox
    end
    KAF->>ATT: consommation NewMessage, état referenced
    S3-)ATT: notification de réplication inter-régions terminée
    ATT->>ATT: état replicated
    ATT->>CEN: StatusUpdate de durabilité sur personal:#35;{user_id}
    CEN-->>TE: pièce jointe répliquée
    TE->>TE: suppression de la copie chiffrée locale
    Note over TD: NewMessage reçu et déchiffré : attachment_id, clé de contenu, SHA-256
    TD->>ENV: GET /v1/attachments/{attachment_id}/download-url
    ENV->>ATT: requête autorisée
    ATT->>CONV: appartenance du demandeur à la conversation
    CONV-->>ATT: membre
    ATT-->>TD: 200, URL GET signée valable 300 s
    TD->>S3: GET du chiffré
    S3-->>TD: 200
    TD->>TD: vérification du SHA-256, déchiffrement par blocs, cache IndexedDB
    loop Toutes les heures
        JAN->>JAN: pièces jointes pending ou uploaded créées il y a plus de 24 h
        JAN->>S3: suppression des objets
        JAN->>JAN: état purged
    end
```

États d'une pièce jointe :

| État | Entrée | Sortie |
| --- | --- | --- |
| `pending` | URL de téléversement émise | `uploaded` à la notification de création ; `purged` après 24 h |
| `uploaded` | Objet présent, taille réelle conforme à la taille déclarée | `referenced` à la consommation du message ; `purged` après 24 h |
| `referenced` | Message persisté qui la référence | `replicated` à la notification de réplication |
| `replicated` | Objet présent dans la région de reprise | Suppression à l'expiration du message (H-09) |
| `lost` | Bascule régionale avant réplication | `replicated` après réémission par le terminal émetteur |
| `purged` | Suppression d'un orphelin | État final |

Contraintes de l'URL de téléversement, incluses dans la signature : taille exacte (`Content-Length`), somme de contrôle SHA-256, écriture conditionnelle `If-None-Match: *` (usage unique), étiquette `state=pending`, chiffrement SSE-KMS. La clé d'objet est préfixée par `conversation_id` et suffixée par une valeur aléatoire. Le type déclaré est vérifié par rapport à une liste de catégories autorisées ; le contenu, chiffré, ne peut pas l'être. Une règle de cycle de vie S3 supprime les objets encore étiquetés `pending` après 2 jours (filet de sécurité de la purge horaire), et tous les objets après 31 jours.

### DEC-21 — Durabilité couplée d'un message et de ses pièces jointes

Décision : un message qui référence une pièce jointe n'est accepté qu'une fois l'objet présent et complet dans S3. Il n'est réputé durable au niveau régional qu'après réplication de l'objet. Jusque-là, le terminal émetteur conserve la copie chiffrée et la clé de contenu (§3.3 et §4 de [CLAUDE.md](../CLAUDE.md)).

| Axe | Justification |
| --- | --- |
| Latence | Le contrôle d'état ne concerne que 1 % des messages (H-17) et ne coûte qu'un appel interne ; la réplication inter-régions est attendue hors du chemin critique. |
| Sécurité | Aucun destinataire ne reçoit un message dont la pièce jointe n'existe pas ; après une bascule régionale, toute pièce jointe non répliquée reste restaurable tant que le terminal émetteur conserve sa copie. |
| FinOps | La copie locale est temporaire (15 min au plus dans 99,99 % des cas, engagement de S3 Replication Time Control) ; aucun stockage serveur supplémentaire. |
| Complexité d'implémentation | Deux notifications d'événements S3 (création, réplication) et un état supplémentaire par pièce jointe. Risque résiduel : si le terminal émetteur est perdu en même temps que la région, la pièce jointe non répliquée est perdue, et le message l'indique comme indisponible. |

## 6. Matrice FMEA de dégradation gracieuse

Échelles : gravité G de 1 (gêne imperceptible) à 10 (perte de données acquittées ou atteinte à la confidentialité) ; occurrence O de 1 (moins d'une fois par an) à 10 (plusieurs fois par semaine) ; détectabilité D de 1 (détection automatique immédiate) à 10 (non détectable). Criticité = G × O × D. Seuils : 100 et plus, action corrective obligatoire avant mise en production ; de 40 à 99, surveillance renforcée et réévaluation après les tests de charge. Les cotations sont réévaluées à l'issue des campagnes de chaos engineering.

| ID | Défaillance | Détection | Impact | Bascule automatique et retour nominal | G | O | D | Criticité |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FM-01 | Bascule du primaire d'un shard Redis | Événement ElastiCache ; erreurs et délais clients au-delà de 20 ms | Clés des dernières secondes perdues ; diffusion Centrifugo interrompue quelques secondes | Modes dégradés par usage (§6.3.3 de [02](02-architectures-couplees.md)) : envoi sans voie rapide, appartenance lue auprès de `conversation-api`, seaux locaux de limitation par pod Envoy (DEC-24) ; retour automatique à la fin de la bascule | 4 | 4 | 2 | 32 |
| FM-02 | Indisponibilité totale de Redis | Sondes de santé ; taux d'erreur Redis à 100 % | Centrifugo sans moteur ; plus de voie rapide d'idempotence ni de limitation globale | Mêmes modes dégradés ; plafond par utilisateur approché au nombre de pods Envoy près, admission bornée par N3 ; terminaux en long-polling (FM-04) ; déduplication assurée par `messaging-writer` et par le client (DEC-18) | 6 | 2 | 2 | 24 |
| FM-03 | Perte d'un nœud Centrifugo | Sondes Kubernetes ; chute du nombre de connexions | Reconnexion d'environ 25 000 terminaux | Reconnexion avec gigue sur les autres nœuds, au plus 5 000 connexions/s ; reprise par l'historique de 120 s, sinon `GET /v1/sync` | 3 | 4 | 2 | 24 |
| FM-04 | Indisponibilité totale de Centrifugo | Échec de 2 tentatives WebSocket de 5 s côté terminal ; sondes synthétiques | Plus de temps réel par WebSocket | Long-polling `GET /v1/sync?wait_seconds=25`, soit 5 s de marge sous le maximum de 30 s ; `sync-api` répond dès qu'un message est consommé (DEC-22). Charge de synchronisation : 150 000 / 25 s = 6 000 requêtes/s au repos, jusqu'à 26 000 requêtes/s au pic, chaque remise (20 000/s, H-14) terminant une attente. Charge totale de l'edge jusqu'à 44 000 requêtes/s (21 000 de H-16, moins 2 500 synchronisations et 500 jetons temps réel sans objet, plus 26 000), soit 2,1 fois H-16 : extension de l'edge par Karpenter, délestage en protection du chemin d'écriture ; capacité vérifiée par un test de charge dédié. Retour au WebSocket par sonde périodique | 5 | 2 | 2 | 20 |
| FM-05 | Lag Kafka supérieur à 10 000 messages | Lag par groupe de consommateurs, exporté vers KEDA et vers le contrôleur de délestage | Latence de bout en bout au-delà du budget ; filigrane retardé | KEDA dès 5 000 messages ; N1 à 10 000, N2 à 50 000, N3 à 200 000 (§4.4 de [02](02-architectures-couplees.md)) ; sortie avec hystérésis à 50 % de chaque seuil pendant 60 s | 5 | 4 | 2 | 40 |
| FM-06 | Perte d'un broker Kafka | `UnderReplicatedPartitions`, sondes Strimzi | Élection de leaders ; nouvelles tentatives des producteurs | Élection KRaft, producteur idempotent ; RPO 0 ; retour nominal < 10 s (S-04) | 4 | 3 | 2 | 24 |
| FM-07 | Kafka sous `min.insync.replicas` (perte de 2 brokers) | `UnderMinIsrPartitionCount` > 0 | Envoi impossible sur les partitions concernées | `POST /v1/messages` répond 503 avec `Retry-After` ; les messages restent dans les files d'émission des terminaux, sans perte ; reprise automatique au retour d'un broker | 8 | 1 | 2 | 16 |
| FM-08 | Perte du primaire PostgreSQL | Expiration du verrou Patroni ; contrôle `/primary` du routeur | Écritures de `messaging-writer` suspendues ; l'envoi n'est pas affecté (log-first) ; les synchronisations servies par les autres réplicas continuent | Promotion du réplica synchrone, objectif < 10 s non encore validé (NFR-RES-08) ; RPO 0 ; reprise de `messaging-writer` depuis ses dernières positions validées | 5 | 3 | 2 | 30 |
| FM-09 | Ancien primaire PostgreSQL isolé (risque de double primaire) | Rétrogradation constatée par Patroni ; alerte en cas de deux membres déclarant le rôle primaire | Aucune transaction ne peut être validée sur l'ancien primaire | Réplication synchrone stricte, chien de garde, routage par rôle (§6.3.2 de [02](02-architectures-couplees.md)) ; réintégration par `pg_rewind` après contrôle | 9 | 1 | 3 | 27 |
| FM-10 | Perte des deux réplicas PostgreSQL | Patroni ; absence de réplica synchrone | Écritures suspendues par le mode strict ; filigrane figé, synchronisation à jour jusqu'au filigrane seulement | Kafka conserve les messages 7 jours ; temps réel inchangé ; reprise de la persistance au retour d'un réplica | 4 | 1 | 2 | 8 |
| FM-11 | Filigrane de stabilité figé | Âge du filigrane > 30 s (deux fois Δ) | Le curseur des terminaux n'avance plus ; les messages restent livrés comme provisoires | Redémarrage de l'instance `messaging-writer` en cause, réaffectation de ses partitions ; aucun effet sur l'envoi | 4 | 2 | 3 | 24 |
| FM-12 | Indisponibilité de S3 | Erreurs sur les PUT et GET côté terminal ; métriques d'erreur S3 ; notifications de création absentes | Plus de nouvelle pièce jointe ni de téléchargement ; les messages texte ne sont pas affectés | Le terminal met la pièce jointe en file dans IndexedDB (état à téléverser) et réessaie avec gigue ; le message qui la référence reste dans l'outbox jusqu'au téléversement (DEC-21) ; les copies déjà en cache restent lisibles | 4 | 2 | 3 | 24 |
| FM-13 | Perte du VPN WireGuard ou du Bastion | Sondes de santé des passerelles et du Bastion ; connexion synthétique d'exploitation toutes les 5 min | Aucun impact sur le plan Public ; plus d'accès humain d'exploitation | Seconde passerelle WireGuard active dans une autre AZ ; reconstruction du Bastion depuis l'image durcie en ≤ 15 min (S-09). Les mécanismes autonomes (Patroni, KEDA, Falco, délestage) continuent sans intervention | 3 | 2 | 2 | 12 |
| FM-14 | Indisponibilité du contrôle d'établissement temps réel (proxys de `sync-api`) | Taux d'erreur des proxys mesuré par Centrifugo ; sondes de connexion synthétiques | Nouvelles connexions WebSocket refusées ; connexions établies maintenues, leur rafraîchissement étant réessayé | Les terminaux qui ne peuvent pas se connecter passent en long-polling (FM-04) ; la révocation reste assurée par l'API serveur de Centrifugo (DEC-23) ; retour automatique au rétablissement | 4 | 2 | 2 | 16 |
| FM-15 | Indisponibilité du stockage historique en lecture | Taux d'erreur des lectures S3 de `sync-api` ; sondes synthétiques de synchronisation à curseur ancien | Les terminaux absents depuis plus de 7 jours ne peuvent pas rattraper leur retard ; les autres synchronisations, l'envoi et le temps réel ne sont pas affectés | `503` avec `Retry-After` sur les seules requêtes à curseur antérieur à la frontière ; le terminal réessaie avec gigue (NFR-SEC-14) et conserve son curseur ; retour automatique au rétablissement de S3 | 4 | 2 | 2 | 16 |
| FM-16 | Échec ou écart de l'archivage d'une partition | Échec d'une étape du protocole du §3.5 ; écart d'empreinte ou réplication incomplète ; alertes d'occupation à 70 et 75 % | Aucune perte : la partition reste dans PostgreSQL et la frontière n'avance pas ; l'occupation croît de 96 à 108 Go par jour de retard | Archivage rejoué au cycle suivant ; extension à chaud du volume à 75 % d'occupation (A1) ; investigation obligatoire de tout écart d'empreinte avant nouvelle tentative | 3 | 3 | 2 | 18 |

Aucun mode de défaillance n'atteint le seuil de 100. FM-05 se situe dans la zone de surveillance renforcée : sa cotation d'occurrence sera confirmée par les tests de charge à 5 000 msg/s et par la mesure du débit réel des consommateurs (paramètre de DEC-19). FM-13 est coté pour une panne isolée : survenant pendant un incident sur le plan Public, sa gravité monterait à 7, soit une criticité de 28, ce qui justifie la seconde passerelle active et la reconstruction automatisée du Bastion.
