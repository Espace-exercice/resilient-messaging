# 01 — Cadrage, bounded contexts et exigences non fonctionnelles

| Attribut | Valeur |
| --- | --- |
| Statut | Livré (prompt 1), révisé (prompt 2 : arbitrages de résilience ; prompt 4 : limitation de débit, budget ; prompt 5 : révocation temps réel, critères d'acceptation de la limitation de débit, H-08, rétention des pièces jointes, budget ; prompt 6 : fenêtre opérationnelle de PostgreSQL, synchronisation des curseurs anciens, intégrité de l'archivage, plafond du coût complet) |
| Référentiel | [CLAUDE.md](../CLAUDE.md) |
| Documents liés | [README.md](../README.md), [02 — Architectures couplées](02-architectures-couplees.md), [03 — Données et flux](03-donnees-et-flux.md), [04 — Sécurité, MITRE ATT&CK et FinOps](04-securite-mitre-finops.md) |
| Identifiants introduits | `H-xx`, `BC-xx`, `NFR-xxx-xx`, `SLI-xx`, `SLO-xx`, `S-xx`, `PO-xx`, `DEC-01` et `DEC-02` |

Ce document fixe ce que la plateforme doit faire et avec quelles garanties. Il ne décrit pas comment les composants sont assemblés : ce point relève de [02 — Architectures couplées](02-architectures-couplees.md). Toute valeur chiffrée provient du §4 de [CLAUDE.md](../CLAUDE.md) ou en est dérivée ; dans ce second cas, le calcul figure à côté de la valeur.

## 1. Périmètre

### 1.1 Dans le périmètre

| Domaine | Contenu |
| --- | --- |
| Conversations | Conversations à deux et groupes jusqu'à 500 membres ; gestion des membres et des rôles (propriétaire, administrateur, membre). |
| Messages | Envoi par `POST /v1/messages`, réception temps réel par WebSocket Centrifugo, repli en long-polling par `GET /v1/sync`. Contenu chiffré de bout en bout par MLS (RFC 9420). |
| Multi-terminal | Plusieurs terminaux par utilisateur (navigateur de bureau, mobile), chacun membre MLS à part entière et porteur de sa propre clé DPoP. |
| Statuts | Accusés de remise par terminal et pointeur de lecture par utilisateur, selon le modèle High-Water Mark (décision actée n° 8). |
| Pièces jointes | Fichiers jusqu'à 100 Mio, chiffrés sur le terminal, téléversés directement vers S3 (décision actée n° 9). |
| Offline-first | Consultation et rédaction hors ligne, file d'émission locale rejouée de manière idempotente au retour du réseau. |
| Notifications | Réveil des terminaux hors ligne par Web Push (RFC 8030), APNs ou FCM. La charge utile ne contient aucun contenu de message. |
| Exploitation | Administration, supervision et réponse à incident, exclusivement par le plan Privé / Exploitation. |

### 1.2 Hors périmètre de la première version

| Sujet | Motif |
| --- | --- |
| Voix et vidéo | Pile média (SFU, TURN) distincte, sans incidence sur les choix de ce document. |
| Recherche plein texte côté serveur | Incompatible avec le chiffrement de bout en bout ; la recherche est locale au terminal, sur l'IndexedDB déchiffré en mémoire. |
| Restauration de l'historique sur un nouveau terminal | MLS ne donne pas accès aux messages antérieurs à l'ajout d'un terminal au groupe ; un mécanisme de partage d'historique fera l'objet d'une étude dédiée. |
| Présence et indicateur de saisie | Fonctions à fort volume et faible valeur, premières candidates au délestage ; reportées après stabilisation du cœur. |
| Fédération inter-organisations, bots et intégrations tierces | Hors de la cible de 12 semaines. |

### 1.3 Canaux et terminaux

- Client web : application monopage React/MobX pour les deux dernières versions majeures de Chrome, Edge, Firefox et Safari (bureau et iOS).
- Mobile : même base de code en Progressive Web App ; une application empaquetée peut être ajoutée sans modifier les contrats, à condition de passer par les mêmes routes et les mêmes canaux.
- Les terminaux sont réputés **non maîtrisés** (BYOD) : aucune hypothèse de MDM, de chiffrement du disque ou d'intégrité du système n'est retenue côté plan Public.

## 2. Hypothèses de dimensionnement

Les hypothèses `H-xx` sont des paramètres de dimensionnement, et non des exigences métier : elles fixent la capacité à installer et les seuils dérivés, sans engager le produit sur un usage. Elles sont soit reprises du §4 de [CLAUDE.md](../CLAUDE.md) (« Référence »), soit posées et justifiées ici (« Hypothèse »), soit calculées (« Dérivée »). Seules les valeurs « Référence » ont valeur d'objectif. Une hypothèse démentie par la mesure est révisée et les valeurs qui en dépendent sont recalculées ; les exigences dont le seuil provient de [CLAUDE.md](../CLAUDE.md) restent inchangées.

| ID | Paramètre | Valeur | Nature | Calcul ou justification |
| --- | --- | --- | --- | --- |
| H-01 | Utilisateurs actifs mensuels | 1 000 000 MAU | Référence | §4 |
| H-02 | Utilisateurs actifs quotidiens | 500 000 DAU | Hypothèse | Ratio DAU/MAU de 50 %, usage professionnel quotidien |
| H-03 | Terminaux par utilisateur connecté | 1,5 | Hypothèse | Un poste de travail pour deux utilisateurs sur trois en plus du mobile |
| H-04 | Connexions WebSocket simultanées au pic | 150 000 | Référence | §4, soit 15 % des MAU et 30 % des DAU |
| H-05 | Débit nominal | 5 000 msg/s | Référence | §4, débit soutenu en heure de pointe |
| H-06 | Capacité installée | 7 500 msg/s | Dérivée | Le débit nominal doit être tenu après perte d'une AZ : 5 000 / 2 AZ = 2 500 msg/s par AZ, × 3 AZ = 7 500 msg/s |
| H-07 | Volume quotidien | 72 000 000 messages | Dérivée | Équivalent de 4 h au débit nominal : 5 000 × 14 400 s. Moyenne journalière 833 msg/s, rapport pic/moyenne de 6, soit 144 messages envoyés par DAU et par jour |
| H-08 | Taille moyenne d'un message stocké | 1 Ko | Hypothèse | Contenu MLS chiffré et métadonnées de la ligne, hors index ; les index sont comptés par le facteur 1,5 de H-10 |
| H-09 | Rétention serveur des messages | 30 jours | Hypothèse | Le serveur conserve le chiffré le temps d'atteindre les terminaux hors ligne ; l'historique de long terme réside sur les terminaux (paramètre arbitré, PO-01) |
| H-10 | Volume utile des messages sur la rétention | 3,24 To par nœud | Dérivée | 72 000 000 × 1 Ko = 72 Go/jour ; × 30 jours = 2,16 To ; × 1,5 pour les index = 3,24 To, soit 108 Go par partition journalière. Depuis DEC-29, PostgreSQL n'en porte que 8 partitions au plus (864 Go par membre), les jours 8 à 30 résidant dans le stockage historique |
| H-11 | Rétention Kafka | 7 jours | Hypothèse | Couvre le rejeu vers PostgreSQL et la reconstruction en région de reprise |
| H-12 | Volume Kafka répliqué | 1,51 To | Dérivée | 72 Go/jour × 7 jours = 504 Go ; × facteur de réplication 3 |
| H-13 | Terminaux destinataires en ligne par message | 4 en moyenne | Hypothèse | Majorité de conversations à deux (destinataire et autres terminaux de l'émetteur), minorité de groupes |
| H-14 | Remises temps réel | 20 000 trames/s | Dérivée | 5 000 msg/s × 4 terminaux (H-13) |
| H-15 | Diffusion maximale d'un message | 750 terminaux | Dérivée | Groupe de 500 membres × 1,5 terminal (H-03) |
| H-16 | Requêtes HTTP au pic | 21 000 req/s | Dérivée | Voir le tableau 2.1 |
| H-17 | Pièces jointes | 720 000 par jour, 360 Go/jour | Hypothèse | 1 % des messages (H-07), taille moyenne 500 Ko ; plafond de 100 Mio par fichier |
| H-25 | Rétention des pièces jointes | 30 jours | Hypothèse | Politique propre, indépendante de H-09 : une révision de la rétention des messages ne la modifie pas ; un message conservé au-delà de H-25 présente sa pièce jointe comme expirée. Les objets orphelins restent purgés après 24 h (NFR-SEC-10) |
| H-26 | Fenêtre opérationnelle de PostgreSQL | 7 jours | Décision (prompt 6) | Jours 8 à 30 de H-09 dans le stockage historique sur S3 (DEC-29 de [03](03-donnees-et-flux.md)). 7 jours couvrent la rétention de Kafka (H-11) : aucun rejeu ne peut écrire dans une partition archivée |

### 2.1 Composition des requêtes HTTP au pic (H-16)

| Route | Débit | Calcul |
| --- | --- | --- |
| `POST /v1/messages` | 5 000 req/s | H-05 |
| `POST /v1/delivery-acks` | 10 000 req/s | 20 000 remises/s (H-14) regroupées par terminal sur une fenêtre de 2 s, à 2 remises par lot en moyenne |
| `PUT /v1/conversations/{conversation_id}/read-pointer` | 2 500 req/s | Une avancée de pointeur pour 4 remises, la lecture étant regroupée par conversation affichée |
| `GET /v1/sync` | 2 500 req/s | Resynchronisations après reconnexion et terminaux en long-polling (5 % des connexions, soit 7 500 terminaux) |
| `POST /v1/realtime/tokens` | 500 req/s | Établissement des connexions temps réel : 150 000 connexions (H-04) pour une durée moyenne de connexion de 300 s, hypothèse majorante pour un parc majoritairement mobile, à mesurer en phase 2. Le maintien des connexions établies ne passe pas par l'edge : Centrifugo le revalide toutes les 300 s auprès de `sync-api` par son proxy de rafraîchissement (DEC-23 dans [02](02-architectures-couplees.md)) |
| Rafraîchissement du jeton d'accès (royaume `public` de Keycloak) | 500 req/s | Jeton d'accès de 300 s au plus (NFR-SEC-03) : 150 000 terminaux connectés / 300 s |
| Total | 21 000 req/s | Hors pièces jointes, dont les octets ne transitent pas par l'edge |

### 2.2 Hypothèses de capacité de la limitation de débit

Les quotas de limitation de débit sont des hypothèses de capacité, au même titre que les autres hypothèses de ce chapitre : ils fixent un ordre de grandeur pour le dimensionnement des compteurs et pour les campagnes de test, sans valeur contractuelle. Le contrat [OpenAPI](../api/openapi.yaml) les reprend à titre indicatif dans l'extension `x-rate-limit` ; un client ne doit pas en dépendre et se règle sur les en-têtes `RateLimit-*` qu'il reçoit.

Deux niveaux s'appliquent cumulativement à chaque opération, sur une fenêtre de 60 s :

- un quota par terminal, dont la clé est le `device_id` porté par le jeton d'accès lié par DPoP ;
- un plafond par utilisateur, dont la clé est le `user_id`, fixé à deux fois le quota par terminal. Il couvre deux terminaux actifs à plein quota, au-delà de la moyenne de 1,5 terminal par utilisateur connecté (H-03), et empêche un utilisateur de multiplier sa capacité en ouvrant des terminaux supplémentaires.

| ID | Opération | Quota par terminal | Plafond par utilisateur | Besoin nominal d'un terminal | Justification du quota |
| --- | --- | --- | --- | --- | --- |
| H-18 | `POST /v1/messages` | 300 | 600 | 2 par minute : 5 000 msg/s (H-05) répartis sur 150 000 terminaux (H-04), soit 0,033 msg/s | Rejeu d'une file d'émission de 300 messages en une minute après reconnexion |
| H-19 | `GET /v1/sync` | 120 | 240 | 2,4 par minute en long-polling (`wait_seconds` de 25 s) | Rattrapage paginé de 12 000 messages par minute (120 pages de 100) |
| H-20 | `PUT /v1/conversations/{conversation_id}/read-pointer` | 120 | 240 | 60 par minute au plus : une avancée par seconde pour la conversation affichée | Passage rapide d'une conversation à l'autre |
| H-21 | `POST /v1/delivery-acks` | 60 | 120 | 30 par minute : un lot toutes les 2 s | Double du besoin nominal ; le plafond par utilisateur couvre quatre terminaux au besoin nominal |
| H-22 | `POST /v1/attachments/presigned-url` | 30 | 60 | 0,02 par minute : 1 % des messages (H-17) | Envoi groupé de 10 pièces jointes, répété trois fois |
| H-23 | `GET /v1/attachments/{attachment_id}/download-url` | 120 | 240 | 0,04 par minute : deux téléchargements par pièce jointe | Défilement d'une conversation riche en pièces jointes |
| H-24 | `POST /v1/realtime/tokens` | 30 | 60 | 0,2 par minute : un établissement de connexion pour 300 s de connexion en moyenne (DEC-23) | Reconnexions répétées, espacées par l'attente exponentielle du terminal ; chaque jeton de connexion est à usage unique |

Règles indépendantes des valeurs, exigées par NFR-SEC-11, NFR-SEC-13 et NFR-SEC-14 et mises en œuvre par DEC-24 dans [02 — Architectures couplées](02-architectures-couplees.md) :

- Cohérence : un compteur est unique par clé (opération, niveau, identifiant, fenêtre) et partagé par toutes les instances Envoy des trois AZ. Aucune instance ne tient de compteur propre en régime nominal.
- Non-contournement : chaque requête est évaluée d'abord sur le quota du terminal, puis, si elle l'a passé, sur le plafond de l'utilisateur ; elle est refusée dès que l'un des deux est atteint. Une requête refusée par le quota du terminal ne consomme pas le plafond de l'utilisateur : un terminal défaillant ne prive pas les autres terminaux de l'utilisateur. L'identité provient du jeton vérifié par OPA, jamais d'un en-tête ou d'un paramètre fourni par le client.
- Atomicité : l'incrément d'un compteur et le contrôle du seuil forment une seule opération atomique sur ElastiCache ; la décision porte sur la valeur renvoyée par l'incrément, sans lecture préalable, ce qui exclut toute perte de mise à jour entre requêtes concurrentes (NFR-SEC-17).
- Résilience : la perte d'un nœud ou d'une AZ ElastiCache provoque la promotion du réplica du shard concerné ; les incréments non encore répliqués peuvent être perdus, ce qui réinitialise au plus une fenêtre de 60 s pour les clés de ce shard (NFR-SEC-17).
- Indisponibilité du comptage : comportement différencié par classe d'opération, défini dans le tableau ci-dessous.
- Refus : réponse `429` au format RFC 9457 (type `rate-limited`), avec `Retry-After` égal au délai restant avant la réinitialisation du compteur dépassé. Les en-têtes `RateLimit-*` décrivent la politique la plus proche de l'épuisement.
- Reprise côté terminal : politique de NFR-SEC-14.

| Classe | Opérations | Comportement si le contrôle de quota ne peut pas être effectué | Justification |
| --- | --- | --- | --- |
| Sensible | `POST /v1/attachments/presigned-url`, `POST /v1/realtime/tokens` | Refus : `503`, type `service-unavailable`, avec `Retry-After`. Le terminal garde la pièce jointe en file (comme en FM-12) ou passe en long-polling (FM-04) | Ouverture d'une capacité coûteuse ou durable (stockage S3, connexion de plusieurs heures) : aucune émission sans contrôle |
| Dégradable | `POST /v1/messages`, `GET /v1/sync`, `PUT /v1/conversations/{conversation_id}/read-pointer`, `POST /v1/delivery-acks`, `GET /v1/attachments/{attachment_id}/download-url` | Admission sous des seaux locaux par pod Envoy à 50 % des quotas, pour le terminal comme pour l'utilisateur ; admission globale bornée par le délestage N3 ; alerte à l'entrée et à la sortie du mode | Un refus ferait d'ElastiCache un point unique de défaillance du chemin d'écriture, contraire à DEC-11 et au mode dégradé de S-05 ; les abus restent bornés par les seaux locaux et l'idempotence |

Les valeurs définitives sont arrêtées à l'issue des campagnes de charge, à partir de trois mesures : les percentiles de latence (NFR-PERF-01 à NFR-PERF-05) avec la limitation active, le taux de refus `429` sur des profils d'usage légitimes simulés, et la consommation de ressources de la limitation elle-même (processeur des pods Envoy et du service de limitation, opérations ElastiCache par seconde). Une valeur révisée met à jour ce tableau et l'extension `x-rate-limit` du contrat, sans changement de version de l'API.

## 3. Découpage en bounded contexts

### 3.1 Contextes

| ID | Bounded context | Type de sous-domaine | Responsabilités | Unités déployables |
| --- | --- | --- | --- | --- |
| BC-01 | Identité et terminaux | Support | Enregistrement et révocation des terminaux, empreinte de la clé DPoP, couche anticorruption devant Keycloak | `device-registry` ; Keycloak |
| BC-02 | Conversations | Cœur | Cycle de vie des conversations, appartenance (500 membres au plus), rôles, invariants d'autorisation objet | `conversation-api` |
| BC-03 | Messagerie | Cœur | Acceptation des messages, idempotence, attribution du `msg_id`, écriture log-first dans Kafka, persistance par lots | `messaging-api`, `messaging-writer` |
| BC-04 | Synchronisation et remise | Cœur | `GET /v1/sync`, filigrane de stabilité, pointeurs High-Water Mark, diffusion vers Centrifugo | `sync-api`, `fanout-worker` |
| BC-05 | Groupes et clés MLS | Cœur | Annuaire de KeyPackages, validation des credentials, rôle de Delivery Service MLS (ordonnancement des Commits) | `mls-directory` |
| BC-06 | Pièces jointes | Support | Émission des URL pré-signées, contrôle de taille, de type et d'appartenance, purge des objets orphelins | `attachments-api`, `attachments-janitor` |
| BC-07 | Notifications | Support | Réveil des terminaux hors ligne, sans contenu | `push-worker` |
| BC-08 | Audit et conformité | Générique | Collecte des événements de sécurité et d'administration, scellement WORM | Chaîne P4 (voir [02](02-architectures-couplees.md)) |
| BC-09 | Administration | Support | Révocation de comptes et de terminaux, gestion des incidents, opérations de support ; exposé uniquement sur le plan Privé | `admin-api` |

### 3.2 Carte des contextes

Les flèches vont du contexte amont vers le contexte aval. Abréviations : OHS (Open Host Service), PL (Published Language), ACL (Anti-Corruption Layer), C/S (Customer/Supplier), CF (Conformist).

```mermaid
flowchart LR
    subgraph CORE["Domaine cœur"]
        BC02["BC-02 Conversations"]
        BC03["BC-03 Messagerie"]
        BC04["BC-04 Synchronisation et remise"]
        BC05["BC-05 Groupes et clés MLS"]
    end
    subgraph SUP["Sous-domaines de support"]
        BC01["BC-01 Identité et terminaux"]
        BC06["BC-06 Pièces jointes"]
        BC07["BC-07 Notifications"]
        BC09["BC-09 Administration"]
    end
    subgraph GEN["Sous-domaines génériques et systèmes externes"]
        KC["Keycloak"]
        BC08["BC-08 Audit et conformité"]
        S3EXT["Amazon S3"]
        PUSH["Web Push, APNs, FCM"]
    end

    KC -->|"ACL"| BC01
    BC01 -->|"OHS / PL : user_id, device_id"| BC02
    BC01 -->|"OHS / PL : device_id"| BC04
    BC02 -->|"C/S : appartenance"| BC03
    BC02 -->|"C/S : appartenance"| BC04
    BC02 -->|"C/S : appartenance"| BC06
    BC02 <-->|"Partenariat : membres et état MLS"| BC05
    BC03 -->|"PL : NewMessage, topic msg"| BC04
    BC03 -->|"PL : NewMessage, topic msg"| BC07
    S3EXT -->|"CF"| BC06
    PUSH -->|"ACL"| BC07
    BC01 -->|"OHS"| BC09
    BC02 -->|"OHS"| BC09
    BC01 -->|"CF : événements d'authentification"| BC08
    BC09 -->|"CF : actions d'administration"| BC08
```

Points structurants de la carte :

- BC-02 et BC-05 sont en partenariat : l'ajout d'un membre exige à la fois une décision d'appartenance (BC-02) et un Commit MLS consommant un KeyPackage (BC-05). L'ordre de ces deux opérations est fixé dans [03 — Données et flux](03-donnees-et-flux.md).
- Le seul langage publié entre contextes cœur est celui des événements `NewMessage`, `DeliveryAck`, `ReadPointer` et `StatusUpdate`, formalisé par le contrat [AsyncAPI](../api/asyncapi.yaml). Aucun contexte ne lit la base d'un autre, à une exception près : BC-03 publie pour `sync-api` une vue en lecture seule, versionnée comme un contrat (DEC-22 dans [03 — Données et flux](03-donnees-et-flux.md)).
- BC-03 et BC-04 consultent l'appartenance via l'API interne de BC-02, avec un cache Redis invalidé explicitement par BC-02 à chaque changement de membres.

### DEC-01 — Un service déployable par responsabilité, données privées par contexte

Décision : chaque bounded context est implémenté par un ou deux microservices Node.js/TypeScript qui possèdent leur schéma de données de manière exclusive. Les échanges entre contextes passent par des API internes versionnées ou par les topics Kafka `msg` et `read_pointers`. Un contexte est scindé en deux unités lorsque ses chemins de lecture et d'écriture ont des profils de charge différents (`messaging-api` et `messaging-writer`, `sync-api` et `fanout-worker`).

| Axe | Justification |
| --- | --- |
| Latence | Le chemin critique d'envoi ne traverse qu'un service (`messaging-api`) avant Kafka ; la persistance et la diffusion sont découplées et n'ajoutent pas de latence à l'acquittement. |
| Sécurité | Le rayon d'impact d'une compromission est borné au schéma du contexte ; les politiques SPIFFE et Cilium s'expriment par service, ce qui rend la matrice des flux vérifiable. |
| FinOps | Mise à l'échelle indépendante par KEDA : `fanout-worker` suit le lag Kafka, `sync-api` suit le nombre de requêtes, sans surdimensionner le reste. |
| Complexité d'implémentation | Onze unités déployables restent à la portée d'une équipe hybride si les contrats précèdent le code ; le coût porte sur l'outillage commun (gabarit de service, bibliothèque OpenTelemetry, client Kafka) à livrer en phase 1. |

Alternatives écartées : monolithe modulaire (déploiement couplé, mise à l'échelle uniforme du chemin d'écriture et des consommateurs) ; un service par agrégat (granularité excessive, transactions distribuées inutiles).

## 4. Exigences non fonctionnelles

Chaque exigence porte un identifiant stable, un seuil mesurable et une méthode de vérification. Les campagnes de test citées sont planifiées dans `PLAN.md` (à venir).

### 4.1 Budget de latence de bout en bout

La latence de bout en bout est mesurée entre l'émission de `POST /v1/messages` par le terminal émetteur et la réception de la trame `NewMessage` par le Sync Engine d'un terminal destinataire en ligne sur WebSocket. Le déchiffrement MLS et le rendu sont exclus et font l'objet de NFR-PERF-06.

| Segment | Description | Budget p99 |
| --- | --- | --- |
| L1 | Réseau d'accès : terminal émetteur vers le point d'entrée | 35 ms |
| L2 | Edge : Global Accelerator, NLB, Cilium, Envoy (TLS, WAF, routage) | 10 ms |
| L3 | Autorisation : jeton, preuve DPoP et contexte évalués par OPA | 5 ms |
| L4 | `messaging-api` : validation, appartenance (cache), idempotence, attribution du `msg_id` | 5 ms |
| L5 | Écriture Kafka `acks=all`, réplication inter-AZ, `min.insync.replicas=2` | 25 ms |
| L6 | Consommation par `fanout-worker` et publication vers Centrifugo | 20 ms |
| L7 | Centrifugo vers la sortie edge | 15 ms |
| L8 | Réseau d'accès : point d'entrée vers le terminal destinataire | 35 ms |
| Total | | 150 ms |
| Marge | Écart à l'objectif de 200 ms | 50 ms (25 %) |

La somme des p99 par segment majore le p99 de la somme : le budget est donc conservateur. L'acquittement de l'émetteur intervient après L5 ; son budget est L1 + L2 + L3 + L4 + L5 + 35 ms de retour réseau = 115 ms.

### 4.2 Performance

| ID | Exigence | Seuil | Vérification |
| --- | --- | --- | --- |
| NFR-PERF-01 | Latence de bout en bout d'un message (définition du §4.1) | p99 < 200 ms sur 30 jours glissants | Sondes synthétiques par paires émetteur/destinataire partageant la même horloge, depuis trois points de présence européens ; corrélation par traces OpenTelemetry (`traceparent`) |
| NFR-PERF-02 | Latence d'acquittement de `POST /v1/messages` vue du terminal | p99 < 150 ms (budget 115 ms, marge 35 ms) | Sondes synthétiques ; métriques RUM du client web |
| NFR-PERF-03 | Durée de traitement serveur de `POST /v1/messages`, mesurée par Envoy | p99 < 50 ms (part Envoy de L2, puis L3 à L5 : 45 ms au plus) | Histogrammes Envoy exportés par OpenTelemetry ; test de charge à 5 000 msg/s |
| NFR-PERF-04 | Débit soutenu | 5 000 msg/s pendant 1 h avec NFR-PERF-01 respectée, y compris après perte d'une AZ | Test de charge avec arrêt d'une AZ en cours de palier |
| NFR-PERF-05 | Synchronisation différentielle `GET /v1/sync` avec `limit=100` et `wait_seconds=0`, curseur postérieur à la frontière historique (7 derniers jours, H-26) | p99 < 100 ms côté serveur, soit la moitié du budget de bout en bout | Test de charge ciblé ; histogrammes Envoy et `sync-api` étiquetés par source de lecture |
| NFR-PERF-06 | Traitement client d'une trame reçue : déchiffrement MLS dans le Web Worker, écriture IndexedDB, rendu | p95 < 50 ms sur le terminal de référence (mobile milieu de gamme) | Banc de performance client automatisé ; métriques RUM |
| NFR-PERF-07 | Affichage des conversations au démarrage hors ligne, depuis IndexedDB | p75 < 1 s sur le terminal de référence | Banc de performance client, réseau coupé |
| NFR-PERF-08 | Coût de la limitation de débit sous charge | À 21 000 req/s (H-16) puis à 31 500 req/s (1,5 × H-16) : surcoût de latence p99 ≤ 2 ms par rapport au même test sans limitation, débit admis identique, 0 erreur du service de limitation ; processeur du service de limitation ≤ 60 % et d'ElastiCache ≤ 50 % ; la limitation n'est jamais le premier composant saturé | Test de charge comparatif avec et sans limitation, puis avec coupure d'ElastiCache pour vérifier les deux classes de comportement |
| NFR-PERF-09 | Synchronisation `GET /v1/sync` avec `limit=100` et `wait_seconds=0`, curseur antérieur à la frontière historique (plus de 7 jours, stockage historique, DEC-29) | p99 < 500 ms côté serveur par page, valeur arbitrée au prompt 6 ([04](04-securite-mitre-finops.md), §5.7, O-HIST). Exemption ciblée de NFR-PERF-05, limitée à ces requêtes et jamais étendue aux données des 7 derniers jours | Test de charge ciblé sur des absences de 8 à 30 jours, dont le profil extrême de 1 000 conversations ; histogrammes étiquetés par source de lecture |

### 4.3 Capacité et élasticité

| ID | Exigence | Seuil | Vérification |
| --- | --- | --- | --- |
| NFR-SCAL-01 | Connexions WebSocket simultanées | 150 000, maintenues après reconnexion sur 2 AZ en cas de perte d'une AZ | Test de connexions massives avec arrêt d'une AZ |
| NFR-SCAL-02 | Diffusion dans un groupe de taille maximale | NFR-PERF-01 respectée pour une diffusion vers 750 terminaux (H-15) | Test de charge sur un groupe de 500 membres |
| NFR-SCAL-03 | Réaction de l'autoscaling KEDA sur le lag Kafka | Déclenchement à 5 000 messages de lag par groupe de consommateurs (1 s de production nominale, la moitié du seuil N1) ; nouveaux pods prêts en moins de 30 s sur nœuds disponibles | Test d'injection de charge en créneau ; métriques KEDA |
| NFR-SCAL-04 | Absence d'état local non reconstructible dans les services applicatifs | 0 perte de donnée lors de l'arrêt brutal d'un pod quelconque | Test de chaos : arrêt aléatoire de pods sous charge, contrôle de cohérence |

### 4.4 Disponibilité

| ID | Exigence | Seuil | Vérification |
| --- | --- | --- | --- |
| NFR-DISP-01 | SLO de disponibilité (voir §5) | 99,95 % sur 30 jours glissants | Calcul continu des SLI-01 et SLI-02 |
| NFR-DISP-02 | SLA contractuel | 99,9 % par mois civil | Rapport mensuel issu des mêmes SLI |
| NFR-DISP-03 | Indépendance de l'acceptation des messages vis-à-vis de PostgreSQL | 0 erreur 5xx sur `POST /v1/messages` pendant une promotion Patroni | Test de chaos : arrêt du primaire à 5 000 msg/s |
| NFR-DISP-04 | Aucune fenêtre de maintenance interrompant le service | Mises à jour exclusivement progressives (rolling, canary) | Revue des procédures de déploiement ; SLI pendant les déploiements |

### 4.5 Résilience et cohérence

| ID | Exigence | Seuil | Vérification |
| --- | --- | --- | --- |
| NFR-RES-01 | RPO et RTO par scénario de panne | Valeurs du tableau du §6 | Exercices de reprise trimestriels, un scénario au moins par exercice |
| NFR-RES-02 | Idempotence de l'envoi | Une même `Idempotency-Key` rejouée par un même terminal renvoie le même `msg_id` pendant 24 h au moins ; au-delà, et jusqu'à la fin de la rétention serveur (H-09), la synchronisation préalable au rejeu de la file d'émission garantit l'absence de doublon ; 0 doublon visible, y compris après perte de Redis (DEC-18) | Tests de propriétés avec rejeu, coupure réseau et perte de Redis |
| NFR-RES-03 | Ordre et complétude de la synchronisation | Tous les terminaux observent les messages d'une conversation dans l'ordre des `msg_id` ; aucun message n'apparaît sous le curseur de synchronisation d'un terminal | Tests de propriétés sous injection de fautes (latence, partition, redémarrage de producteurs) |
| NFR-RES-04 | Mode dégradé explicite pour Redis, Centrifugo, Kafka, PostgreSQL et Bastion / VPN | 100 % des dépendances critiques couvertes par la matrice FMEA de [03 — Données et flux](03-donnees-et-flux.md) | Journées de chaos trimestrielles |
| NFR-RES-05 | Absorption d'une tempête de reconnexions | 150 000 reconnexions absorbées en 30 s au plus, à 5 000 nouvelles connexions/s au plus ; 50 000 en 10 s au plus après perte d'une AZ | Test de reconnexion massive ; métriques Envoy et Centrifugo |
| NFR-RES-06 | Délestage progressif | Niveaux N1, N2 et N3 déclenchés à 10 000, 50 000 et 200 000 messages de lag Kafka, soit 2 s, 10 s et 40 s de production nominale | Test d'injection de lag ; contrôle des actions décrites dans [02](02-architectures-couplees.md) |
| NFR-RES-07 | Repli automatique en long-polling | Bascule en 10 s au plus après échec de la connexion WebSocket (2 tentatives de 5 s) | Test client avec WebSocket bloqué par un proxy |
| NFR-RES-08 | Promotion du primaire PostgreSQL | < 10 s entre la perte du primaire et la première écriture réussie de `messaging-writer`, avec 0 transaction validée perdue, 0 double primaire et 0 promotion intempestive. L'objectif est maintenu ; le budget par étape n'est pas validé tant que les tests ne l'ont pas confirmé | Campagne de chaos engineering de [02](02-architectures-couplees.md), §6.3.2 : 100 exécutions par scénario et par palier de réglage, la 99e valeur ordonnée sous 10 s ; essai d'endurance de 72 h sous gigue réseau injectée, sans aucune promotion |
| NFR-RES-09 | Durabilité couplée d'un message et de ses pièces jointes | 0 message acquitté qui référence un objet absent ou incomplet dans S3 ; 0 message réputé durable au niveau régional avant la réplication de ses pièces jointes | Tests d'API sur références invalides ; contrôle quotidien de cohérence entre messages et objets |
| NFR-RES-10 | Préparation de la reprise régionale | Contrôles automatiques au vert : retard de MirrorMaker 2 < 500 ms, retard du réplica PostgreSQL inter-régions < 1 s, 100 % des images déployées présentes dans le registre de la région de reprise, secrets et configurations répliqués | Contrôles quotidiens, revue mensuelle ; exercices de [02](02-architectures-couplees.md), §11.7 |
| NFR-RES-11 | Intégrité de l'archivage historique | 0 partition supprimée de PostgreSQL sans réussite des étapes 1 à 5 du protocole du §3.5 de [03](03-donnees-et-flux.md) (nombre et empreinte identiques, réplication confirmée) ; 0 écart au test d'équivalence entre une synchronisation servie par PostgreSQL et la même servie par le stockage historique | Journal d'archivage contrôlé chaque jour ; test d'équivalence en préproduction à chaque version de `sync-api` et de `history-archiver` ; injection de fautes (objet altéré, réplication incomplète, échantillon divergent) qui doit bloquer la suppression |

### 4.6 Sécurité

| ID | Exigence | Seuil | Vérification |
| --- | --- | --- | --- |
| NFR-SEC-01 | Chiffrement des flux externes | TLS 1.3 exclusivement (RFC 8446), sans 0-RTT | Analyse TLS automatisée hebdomadaire de toutes les adresses publiques |
| NFR-SEC-02 | Chiffrement et authentification des flux intra-cluster | 100 % des flux en mTLS avec identité SPIFFE ; durée de vie des SVID ≤ 1 h | Audit des flux Cilium Hubble : 0 flux en clair entre charges de travail |
| NFR-SEC-03 | Authentification des utilisateurs | OAuth 2.1 avec PKCE (S256) ; jetons d'accès liés par DPoP (RFC 9449), durée de vie ≤ 5 min ; rotation des jetons de rafraîchissement | Tests de conformité ; rejeu d'un jeton depuis un autre terminal refusé |
| NFR-SEC-04 | Confidentialité du contenu | Le serveur ne stocke ni ne journalise aucun contenu en clair (MLS, RFC 9420) | Revue des schémas et des contrats ; analyse des journaux par motifs |
| NFR-SEC-05 | Surface exposée sur Internet | Seuls TCP 443, UDP 443 (plan Public) et UDP 51820 (WireGuard) sont joignables ; aucun port d'administration, de métrique ou de console | Balayage externe continu de toutes les adresses publiques |
| NFR-SEC-06 | Accès privilégiés | 100 % des accès d'exploitation par VPN WireGuard (certificat et MFA) puis Bastion ; 100 % des sessions enregistrées | Contrôle mensuel par échantillonnage des enregistrements |
| NFR-SEC-07 | Isolement d'un pod compromis | < 2 s entre la détection Falco et l'application de la quarantaine réseau | Test mensuel d'intrusion simulée ; mesure entre l'horodatage de l'événement et l'application de la politique |
| NFR-SEC-08 | Protection des données au repos | Clés maîtresses dans AWS KMS (HSM FIPS 140-3 niveau 3) ; AES-256-GCM pour S3 et pour l'IndexedDB du client (clé WebCrypto non extractible) ; volumes EBS chiffrés par KMS | Règles AWS Config ; revue du code client |
| NFR-SEC-09 | Conformité applicative | OWASP ASVS 5.0 niveau 2, niveau 3 pour l'authentification, la gestion de session et la cryptographie ; couverture de l'OWASP API Security Top 10 (2023) | Audit avant mise en production ; tests dynamiques dans la chaîne d'intégration |
| NFR-SEC-10 | Pièces jointes | ≤ 100 Mio par fichier ; URL pré-signées valides 300 s ; purge des objets orphelins après 24 h | Tests d'API ; contrôle quotidien des objets non référencés |
| NFR-SEC-11 | En-têtes de limitation de débit | Toute réponse d'API porte `RateLimit-Limit`, `RateLimit-Remaining` et `RateLimit-Reset`, calculés sur la politique la plus proche de l'épuisement entre le quota du terminal et le plafond de l'utilisateur ; tout refus 429 porte `Retry-After` | Tests de contrat sur le schéma OpenAPI |
| NFR-SEC-12 | Maintien en condition du WAF embarqué | Règles OWASP CRS alignées sur la dernière version publiée sous 30 jours ; règle d'urgence (patch virtuel) en production sous 24 h après la publication d'une vulnérabilité critique exploitée ; 100 % des blocages journalisés avec l'identifiant de règle | Revue mensuelle des versions ; exercice semestriel de patch virtuel ; contrôle des journaux WAF |
| NFR-SEC-13 | Limitation de débit à deux niveaux | Quota par terminal et plafond par utilisateur appliqués cumulativement à chaque opération (§2.2) ; compteurs partagés par toutes les instances Envoy des 3 AZ, d'où au plus 1 % de requêtes acceptées au-delà d'une limite en régime nominal ; un utilisateur qui répartit ses requêtes sur plusieurs terminaux et plusieurs pods Envoy ne dépasse pas son plafond | Test de charge multi-terminaux réparti sur les 3 AZ, comparaison des requêtes acceptées aux limites ; taux de refus 429 inférieur à 0,1 % sur les profils légitimes simulés |
| NFR-SEC-14 | Reprise du terminal après un refus 429 | Aucune nouvelle tentative de l'opération avant `Retry-After` augmenté d'une gigue aléatoire de 0 à 20 %, puis attente exponentielle de [02](02-architectures-couplees.md), §4.3, avec `Retry-After` pour plancher ; aucune perte : message conservé dans la file d'émission sous la même `Idempotency-Key`, pointeurs regroupés (seule la valeur la plus haute par conversation est renvoyée) ; ralentissement préventif lorsque `RateLimit-Remaining` atteint 0 | Tests du Sync Engine sous refus injectés ; contrôle de l'absence de rafale à l'échéance de `Retry-After` |
| NFR-SEC-15 | Révocation des accès temps réel | Déconnexion d'une connexion établie ≤ 1 s au p99 après l'événement de révocation (terminal, compte, retrait d'un membre pour sa souscription), et ≤ 300 s dans tous les cas ; 0 connexion ouverte avec un jeton émis avant la révocation ; 0 réutilisation d'un jeton de connexion déjà consommé | Tests automatisés de révocation sous charge : horodatage de l'événement et de la fermeture ; tentative de connexion avec un ancien jeton et avec un jeton rejoué |
| NFR-SEC-16 | Révocation d'un accès d'exploitation | ≤ 5 s au p99 entre l'événement de révocation (alerte Suricata ou décision du portail) et l'impossibilité effective d'utiliser le tunnel, mesurée par l'échec de paquets de sonde émis toutes les 100 ms dans le tunnel | Test mensuel par signature Suricata de test ; mesure de l'intervalle entre l'horodatage de l'alerte et le premier paquet de sonde perdu sans reprise |
| NFR-SEC-17 | Comptage de la limitation de débit | Incrément et contrôle de seuil atomiques ; perte d'un nœud ou d'une AZ ElastiCache sans interruption au-delà de la bascule (≤ 60 s, S-05), avec au plus une fenêtre de 60 s réinitialisée par clé ; comportement en cas d'indisponibilité conforme à la classe de l'opération (§2.2) | Test de concurrence sur une même clé (requêtes acceptées ≤ limite + nombre de pods Envoy) ; bascule ElastiCache provoquée pendant un test de charge ; coupure d'ElastiCache avec contrôle des réponses par classe |

### 4.7 Protection des données personnelles

| ID | Exigence | Seuil | Vérification |
| --- | --- | --- | --- |
| NFR-PRIV-01 | Localisation des données | 100 % des données, sauvegardes et journaux dans des régions AWS de l'Union européenne | Politique de contrôle de service AWS Organizations refusant les autres régions ; règles AWS Config |
| NFR-PRIV-02 | Minimisation | Métadonnées de message purgées au-delà de la durée paramétrée par H-09, dans PostgreSQL comme dans le stockage historique et sa réplique ; journaux applicatifs sans contenu ni jeton | Revue des schémas de journaux ; analyse automatique par motifs ; contrôle quotidien de l'absence d'objet historique de plus de 31 jours |
| NFR-PRIV-03 | Effacement d'un compte | Suppression des données serveur sous 30 jours, dans la limite des obligations légales de conservation des journaux | Test de bout en bout de la procédure ; registre des traitements |

### 4.8 Observabilité

| ID | Exigence | Seuil | Vérification |
| --- | --- | --- | --- |
| NFR-OBS-01 | Propagation du contexte de trace | 100 % des requêtes et des enregistrements Kafka portent l'en-tête W3C `traceparent` | Tests de contrat ; contrôle d'échantillons dans ClickHouse |
| NFR-OBS-02 | Échantillonnage des traces | Conservation de 100 % des traces en erreur ou de durée > 200 ms (seuil du SLO), 1 % des autres, soit 210 traces/s au pic (21 000 req/s × 1 %) | Revue de configuration du Collector ; volumétrie ClickHouse |
| NFR-OBS-03 | Synchronisation des horloges | Écart ≤ 1 ms sur tous les nœuds (Amazon Time Sync Service, chrony), condition de la monotonie des UUIDv7 et du filigrane de stabilité | Métrique d'écart chrony avec alerte |
| NFR-OBS-04 | Journal d'audit | Événements de sécurité et d'administration scellés sur S3 Object Lock en mode conformité pendant 365 jours (voir PO-04) | Contrôle de configuration du compartiment ; test de suppression refusée |

### 4.9 Coût, maintenabilité et compatibilité

| ID | Exigence | Seuil | Vérification |
| --- | --- | --- | --- |
| NFR-COST-01 | Budget d'infrastructure | < 15 000 € par mois, soit < 0,015 € / MAU / mois, pour les seuls services d'infrastructure AWS de production et de reprise ; modèle détaillé dans [04 — Sécurité, MITRE ATT&CK et FinOps](04-securite-mitre-finops.md), §5 ; tenue assurée par le scénario S2 retenu (PO-08). Contrainte moins forte que NFR-COST-02, qui porte le budget total du §4 de [CLAUDE.md](../CLAUDE.md) ; elle reste suivie pour l'infrastructure seule (PO-09) | Rapport mensuel AWS Cost Explorer par étiquette de contexte ; détection d'anomalies |
| NFR-COST-02 | Coût complet d'exploitation | Infrastructure et plan de support AWS Business < 15 000 € par mois, soit < 0,015 € / MAU / mois : budget mensuel total du §4 de [CLAUDE.md](../CLAUDE.md), plafond fixé au prompt 6 ; infrastructure, support et outillage d'exploitation ventilés séparément, chacun rapporté au MAU ; 100 % de la dépense mensuelle classée dans l'une de ces rubriques. Le coût du support est recalculé sur le tarif souscrit (PO-09) | Rapport mensuel de coûts ; contrôle de la ventilation ; recalcul à la souscription du support |
| NFR-MAINT-01 | Primauté des contrats | 0 changement incompatible des contrats OpenAPI et AsyncAPI sans nouvelle version majeure | Détection des ruptures de contrat dans la chaîne d'intégration |
| NFR-MAINT-02 | Indépendance des déploiements | Chaque unité déployable est livrée sans redéploiement des autres | Revue de la chaîne de déploiement |
| NFR-MAINT-03 | Infrastructure décrite par le code | 100 % des ressources AWS et Kubernetes créées depuis un dépôt versionné ; 0 modification manuelle en production | Détection de dérive quotidienne |
| NFR-COMP-01 | Navigateurs supportés | Deux dernières versions majeures de Chrome, Edge, Firefox et Safari (bureau et iOS) | Matrice de tests automatisés |
| NFR-UX-01 | Accessibilité | WCAG 2.2 niveau AA (référentiel RGAA pour la France) | Audit d'accessibilité avant mise en production |

## 5. Engagements SLO et SLA

### 5.1 Indicateurs

| ID | Indicateur | Définition | Point de mesure |
| --- | --- | --- | --- |
| SLI-01 | Disponibilité de l'envoi | Part des requêtes `POST /v1/messages` valides servies sans erreur 5xx ; les réponses 4xx, dont 429, sont exclues du dénominateur | Envoy, complété par les sondes synthétiques pour les pannes en amont d'Envoy |
| SLI-02 | Disponibilité de la synchronisation | Même définition pour `GET /v1/sync` | Envoy et sondes synthétiques |
| SLI-03 | Latence de bout en bout | p99 de la mesure définie au §4.1 | Sondes synthétiques |

### 5.2 Objectifs et budget d'erreur

| ID | Objectif | Fenêtre | Budget d'erreur |
| --- | --- | --- | --- |
| SLO-01 | SLI-01 ≥ 99,95 % | 30 jours glissants | 0,05 % × 43 200 min = 21,6 min d'indisponibilité équivalente |
| SLO-02 | SLI-02 ≥ 99,95 % | 30 jours glissants | 21,6 min |
| SLO-03 | SLI-03 < 200 ms | 30 jours glissants | Non applicable (seuil de percentile) |
| SLA | SLI-01 et SLI-02 ≥ 99,9 % | Mois civil | 0,1 % × 43 200 min = 43,2 min (mois de 30 jours) |

L'écart entre SLO et SLA laisse 21,6 minutes par mois pour absorber une dérive avant toute pénalité contractuelle. Les modalités de pénalité relèvent du contrat et ne sont pas traitées ici.

### 5.3 Politique de budget d'erreur et alertes

| Consommation du budget mensuel | Conséquence |
| --- | --- |
| 2 % en 1 h (taux de combustion 14,4) | Astreinte appelée immédiatement |
| 5 % en 6 h (taux de combustion 6) | Astreinte appelée immédiatement |
| 10 % en 3 jours (taux de combustion 1) | Ticket traité en heures ouvrées |
| 50 % avant le quinzième jour | Gel des déploiements à risque, priorité aux actions de fiabilité |
| 100 % | Gel des évolutions fonctionnelles jusqu'au retour sous l'objectif |

Chaque alerte de combustion est confirmée par une fenêtre courte (5 min pour la fenêtre de 1 h, 30 min pour celle de 6 h) afin d'éviter les alertes résiduelles après résolution.

## 6. RPO et RTO par scénario de panne

Conformément au §4 de [CLAUDE.md](../CLAUDE.md), le RPO est distingué par nature de donnée : les données transactionnelles (messages acquittés, pointeurs, métadonnées) d'une part, les objets binaires (pièces jointes) d'autre part. Un message qui référence une pièce jointe n'est jamais réputé plus durable qu'elle (NFR-RES-09). Le RTO est mesuré jusqu'au retour des SLI-01 et SLI-02 au-dessus de l'objectif.

| ID | Scénario | RPO | RTO | Mécanisme et calcul |
| --- | --- | --- | --- | --- |
| S-01 | Perte d'un pod applicatif | 0 | < 10 s | Sondes de disponibilité (3 échecs à 2 s) et détection de valeurs aberrantes par Envoy ; le terminal rejoue avec la même `Idempotency-Key` |
| S-02 | Perte d'un nœud | 0 | < 10 s en HTTP ; ≤ 30 s en WebSocket | Éjection par Envoy en quelques secondes ; reconnexion des terminaux dans la fenêtre de 30 s (NFR-RES-05) |
| S-03 | Perte du primaire PostgreSQL | 0 | < 10 s (objectif maintenu, budget non validé : NFR-RES-08) | Réplication synchrone stricte, promotion Patroni ; l'envoi n'est pas interrompu grâce à l'écriture log-first (NFR-DISP-03). L'absence de double primaire prime sur le délai : si Patroni ne permet pas de tenir l'objectif sans réduire cette sûreté, la décision actée n° 5 est réexaminée |
| S-04 | Perte d'un broker Kafka | 0 | < 10 s | `acks=all`, facteur de réplication 3, `min.insync.replicas=2` ; élection de leader KRaft et rejeu par le producteur idempotent. Objectif aligné sur celui de PostgreSQL |
| S-05 | Perte du primaire Redis | Sans objet | 0 en mode dégradé ; ≤ 60 s en nominal | Redis ne porte aucune donnée de référence : l'idempotence est garantie en dernier ressort par PostgreSQL, Centrifugo bascule les terminaux sur `GET /v1/sync` |
| S-06 | Indisponibilité totale de Centrifugo | 0 | ≤ 10 s | Repli en long-polling (NFR-RES-07) ; aucun message n'est détenu par Centrifugo |
| S-07 | Perte d'une AZ | 0 | ≤ 60 s | Détection ≤ 20 s (2 contrôles de santé à 10 s) ; promotions PostgreSQL et Kafka < 10 s, en parallèle ; reconnexion de 50 000 terminaux en 10 s à 5 000 connexions/s ; total ≤ 40 s, marge 20 s |
| S-08 | Perte de la région primaire | ≤ 1 s (données transactionnelles) ; ≤ 15 min (pièces jointes) | ≤ 30 min | Voir DEC-02 et la procédure de [02](02-architectures-couplees.md), §11 : décision ≤ 10 min, promotion des données ≤ 10 min, montée en charge et bascule du trafic ≤ 10 min. Les pièces jointes non encore répliquées sont réémises depuis la copie conservée par le terminal émetteur (DEC-21) |
| S-09 | Perte du VPN ou du Bastion | Sans objet | ≤ 15 min | Aucun effet sur le plan Public ; reconstruction depuis une image durcie par groupe d'autoscaling, en moins de 5 min, puis contrôles d'intégrité ; procédure de bris de glace documentée |
| S-10 | Corruption logique ou erreur humaine | ≤ 60 s | ≤ 4 h | Restauration PITR par archivage WAL (`archive_timeout` de 60 s) ; 889 Go au plus (8 partitions de 108 Go, H-10 et H-26, et 25 Go de tables de pointeurs) à 500 Mo/s = 30 min, le stockage historique, immuable et versionné, n'étant pas restauré, puis rejeu WAL et Kafka (7 jours, H-11) ; total ≤ 4 h |

### DEC-02 — Région primaire à Paris, région de reprise à Francfort en pilot light

Décision : la région primaire est `eu-west-3` (Paris), sur 3 AZ. La région de reprise est `eu-central-1` (Francfort), en pilot light : réplication continue des données, calcul minimal. La réplication combine MirrorMaker 2 pour les topics `msg` et `read_pointers` (retard surveillé, alerte à 500 ms), un standby cluster PostgreSQL asynchrone inter-régions et la réplication S3 inter-régions. Les deux régions sont derrière les mêmes adresses anycast AWS Global Accelerator ; la bascule est une décision humaine qui modifie la répartition du trafic, sans changement DNS. Après promotion, `messaging-writer` rejoue le topic `msg` répliqué depuis la dernière position persistée ; l'écriture est idempotente sur le `msg_id`. La formalisation opérationnelle (RTO, composants maintenus actifs, montée en charge, artefacts, secrets, procédure de bascule, tests) figure au §11 de [02 — Architectures couplées](02-architectures-couplees.md).

| Axe | Justification |
| --- | --- |
| Latence | Aucune écriture synchrone inter-régions sur le chemin critique : le budget de 25 ms de L5 reste intra-régional. Paris et Francfort sont distants d'environ 10 ms, ce qui permet un retard de réplication très inférieur à la seconde. |
| Sécurité | Les deux régions sont dans l'Union européenne (NFR-PRIV-01). La bascule manuelle évite un double primaire en cas de partition entre régions. |
| FinOps | Le pilot light limite le coût permanent au stockage répliqué, à 3 brokers Kafka, à un standby cluster PostgreSQL de 2 membres et à un plan de contrôle EKS minimal, sans dupliquer la flotte applicative. Le chiffrage figure dans [04 — Sécurité, MITRE ATT&CK et FinOps](04-securite-mitre-finops.md) : 3 470 € par mois dans le scénario S0, soit 22 % du total ; 2 501 € dans le scénario S2, qui réduit le pilot light (A2) sous condition d'un exercice de reprise régionale démontré (§5.6). |
| Complexité d'implémentation | Le RPO ≤ 1 s repose sur une seule grandeur surveillée, le retard de MirrorMaker 2. La procédure de reprise est scriptée et exercée chaque trimestre. Un actif-actif multi-région imposerait un ordonnancement global des Commits MLS et des `msg_id`, hors de portée de la cible de 12 semaines. |

Alternatives écartées : actif-actif multi-région (ordonnancement global, coût doublé) ; sauvegarde et restauration seules (RPO ≤ 1 s inatteignable) ; warm standby à pleine capacité (coût permanent sans bénéfice sur le RTO de 30 min).

## 7. Matrices de conformité

Statuts : « Couvert » (mécanisme d'architecture identifié et vérifiable), « Partiel » (complément organisationnel requis), « Délégué » (responsabilité du fournisseur cloud au titre du modèle de responsabilité partagée), « Hors architecture » (processus organisationnel).

### 7.1 ISO/IEC 25010:2023

| Caractéristique | Sous-caractéristiques visées | Exigences | Mécanismes d'architecture | Statut |
| --- | --- | --- | --- | --- |
| Adéquation fonctionnelle | Complétude, exactitude | NFR-RES-02, NFR-RES-03 | Idempotence par `client_msg_id`, filigrane de stabilité, pointeurs High-Water Mark | Couvert |
| Efficacité de performance | Comportement temporel, utilisation des ressources, capacité | NFR-PERF-01 à 09, NFR-SCAL-01 à 03 | Budget de latence par segment, écriture log-first, autoscaling KEDA, nœuds Graviton | Couvert |
| Compatibilité | Coexistence, interopérabilité | NFR-COMP-01, NFR-MAINT-01 | Contrats OpenAPI 3.1.0 et AsyncAPI 3.0.0, MLS normalisé, Web Push normalisé | Couvert |
| Capacité d'interaction | Accessibilité, protection contre les erreurs de l'utilisateur | NFR-UX-01, NFR-PERF-07 | Offline-first, file d'émission locale, accessibilité WCAG 2.2 AA | Partiel |
| Fiabilité | Disponibilité, tolérance aux pannes, récupérabilité | NFR-DISP-01 à 04, NFR-RES-01 à 11 | 3 AZ, Patroni synchrone strict, Kafka répliqué, modes dégradés, région de reprise | Couvert |
| Sécurité | Confidentialité, intégrité, non-répudiation, authenticité, imputabilité, résistance | NFR-SEC-01 à 17, NFR-OBS-04 | MLS, DPoP, mTLS SPIFFE, OPA, Falco, journal WORM | Couvert |
| Maintenabilité | Modularité, modifiabilité, testabilité | NFR-MAINT-01 à 03 | Bounded contexts (DEC-01), primauté des contrats, infrastructure décrite par le code | Couvert |
| Flexibilité | Adaptabilité, scalabilité, installabilité | NFR-SCAL-03, NFR-SCAL-04 | Services sans état, KEDA, conteneurs ARM64 multi-AZ | Couvert |
| Sûreté | Contraintes opérationnelles, retour à un état sûr | NFR-RES-06, NFR-SEC-07 | Délestage N1 à N3, quarantaine réseau automatique | Couvert |

### 7.2 ISO/IEC 27001:2022, annexe A

La matrice retient les mesures sur lesquelles l'architecture a une incidence directe. Les mesures physiques (thème 7) sont déléguées à AWS au titre de 5.23.

| Mesure | Intitulé | Mise en œuvre | Exigences | Statut |
| --- | --- | --- | --- | --- |
| 5.15 | Contrôle d'accès | OAuth 2.1 + PKCE, OPA, contrôle d'appartenance objet dans chaque service | NFR-SEC-03 | Couvert |
| 5.17 | Informations d'authentification | Jetons courts liés par DPoP ; MFA WebAuthn pour l'exploitation | NFR-SEC-03, NFR-SEC-06 | Couvert |
| 5.23 | Sécurité des services cloud | Région UE, politiques de contrôle de service, modèle de responsabilité partagée documenté | NFR-PRIV-01 | Partiel |
| 5.24 à 5.26 | Gestion des incidents | Détection Falco et Suricata, quarantaine automatique, astreinte | NFR-SEC-07 | Partiel |
| 5.28 | Collecte des preuves | Pods mis en quarantaine conservés pour analyse, enregistrements de session et journaux WORM | NFR-OBS-04 | Couvert |
| 5.30 | Préparation des TIC à la continuité | Scénarios S-01 à S-10, région de reprise (DEC-02), exercices trimestriels | NFR-RES-01 | Couvert |
| 5.33 | Protection des enregistrements | S3 Object Lock en mode conformité | NFR-OBS-04 | Couvert |
| 5.34 | Vie privée et protection des données personnelles | Chiffrement de bout en bout, minimisation, effacement | NFR-PRIV-01 à 03 | Partiel |
| 6.7 | Travail à distance | Plan Public conçu pour des terminaux non maîtrisés ; exploitation à distance par WireGuard et Bastion | NFR-SEC-03, NFR-SEC-06 | Couvert |
| 8.1 | Terminaux des utilisateurs | IndexedDB chiffré, clé non extractible, effacement cryptographique à la révocation | NFR-SEC-08 | Couvert |
| 8.2 | Droits d'accès privilégiés | Comptes nominatifs à privilèges limités dans le temps, rebond obligatoire par le Bastion | NFR-SEC-06 | Couvert |
| 8.3 | Restriction d'accès à l'information | Chiffrement MLS, autorisation objet, schémas privés par contexte | NFR-SEC-04 | Couvert |
| 8.5 | Authentification sécurisée | TLS 1.3, DPoP, mTLS SPIFFE | NFR-SEC-01 à 03 | Couvert |
| 8.6 | Dimensionnement | Hypothèses H-01 à H-26, capacité N+1 par AZ (H-06), KEDA | NFR-SCAL-01 à 03 | Couvert |
| 8.8 | Gestion des vulnérabilités techniques | Analyse des images, mises à jour progressives, balayage externe | NFR-SEC-05 | Partiel |
| 8.9 | Gestion des configurations | Infrastructure décrite par le code, détection de dérive | NFR-MAINT-03 | Couvert |
| 8.12 | Prévention de la fuite de données | Aucun contenu en clair côté serveur ; politiques de sortie Cilium par nom de domaine | NFR-SEC-04 | Couvert |
| 8.13 | Sauvegarde des informations | Archivage WAL et PITR, rétention Kafka, réplication inter-régions | NFR-RES-01 | Couvert |
| 8.14 | Redondance des moyens de traitement | 3 AZ, capacité installée de 7 500 msg/s (H-06) | NFR-PERF-04 | Couvert |
| 8.15 | Journalisation | OpenTelemetry, Loki, ClickHouse, journal d'audit WORM | NFR-OBS-01, NFR-OBS-04 | Couvert |
| 8.16 | Activités de surveillance | Falco eBPF, Suricata, alertes de combustion du budget d'erreur | NFR-SEC-07 | Couvert |
| 8.17 | Synchronisation des horloges | Amazon Time Sync Service, écart ≤ 1 ms | NFR-OBS-03 | Couvert |
| 8.20 à 8.22 | Sécurité, services et cloisonnement des réseaux | Plans d'accès séparés, politiques Cilium par identité, matrice des flux de [02](02-architectures-couplees.md) | NFR-SEC-02, NFR-SEC-05 | Couvert |
| 8.24 | Utilisation de la cryptographie | TLS 1.3, MLS, AES-256-GCM, KMS FIPS 140-3 niveau 3 | NFR-SEC-01, NFR-SEC-08 | Couvert |
| 8.25 à 8.29 | Développement et tests sécurisés | ASVS 5.0, primauté des contrats, tests dynamiques | NFR-SEC-09, NFR-MAINT-01 | Partiel |
| 8.31 | Séparation des environnements | Comptes AWS distincts par environnement et compte dédié aux journaux | NFR-OBS-04 | Couvert |
| 8.32 | Gestion des changements | Déploiements progressifs, gel sur budget d'erreur | NFR-DISP-04 | Couvert |
| 5.1 à 5.6, 6.1 à 6.6 | Politiques, rôles, ressources humaines | Processus de l'organisation | Aucune | Hors architecture |

### 7.3 AWS Well-Architected Framework

| Pilier | Principes appliqués | Mécanismes | Exigences | Écart résiduel |
| --- | --- | --- | --- | --- |
| Excellence opérationnelle | Opérations décrites par le code, changements fréquents et réversibles, apprentissage sur incident | Infrastructure décrite par le code, déploiements progressifs, SLO et budget d'erreur, revues post-incident | NFR-MAINT-02, NFR-MAINT-03, NFR-DISP-04 | Procédures d'exploitation à rédiger en phase 4 |
| Sécurité | Identité forte, traçabilité, sécurité à chaque couche, protection des données en transit et au repos | Zero Trust, DPoP, SPIFFE, OPA, MLS, KMS, Falco, Suricata, WORM | NFR-SEC-01 à 17 | Risques résiduels de la couverture MITRE ATT&CK de [04](04-securite-mitre-finops.md), §3 |
| Fiabilité | Reprise automatique, test des procédures de reprise, mise à l'échelle horizontale | 3 AZ, Patroni, Kafka répliqué, modes dégradés, région de reprise | NFR-DISP-01 à 03, NFR-RES-01 à 07 | Bascule régionale manuelle (choix assumé, DEC-02) |
| Efficacité de performance | Architectures sans serveur ou élastiques, expérimentation, sympathie mécanique | Graviton ARM64, HTTP/3, KEDA, écriture log-first | NFR-PERF-01 à 09 | Mesures de référence établies en phase 2 du plan de réalisation, validées en phase 4 ([PLAN.md](../PLAN.md)) |
| Optimisation des coûts | Modèle de consommation, mesure de l'efficacité, attribution des dépenses | KEDA, pilot light, étiquetage par contexte, Graviton | NFR-COST-01 | Socle chiffré au-dessus du budget de 4,9 % ; scénario S2 retenu (PO-08), plafond support inclus à confirmer (PO-09) |
| Durabilité | Maximisation de l'utilisation, matériel efficient | Graviton, autoscaling, rétentions bornées (H-09, H-11) | NFR-SCAL-03 | Indicateurs carbone non suivis à ce stade |

## 8. Points ouverts et arbitrages

| ID | Sujet | Statut | Décision ou proposition |
| --- | --- | --- | --- |
| PO-01 | Rétention serveur de 30 jours (H-09) | Arbitré (prompts 2 et 5) | Conservée à 30 jours. La réduction proposée au prompt 4 (P1, 21 jours) est refusée provisoirement : elle exige la validation explicite du responsable produit, puis la vérification de la compatibilité légale et contractuelle, une information claire des utilisateurs et le maintien des politiques propres des pièces jointes (H-25), des sauvegardes et du journal d'audit. Chiffrages comparatifs à 21, 30 et 45 jours au §5.6 de [04](04-securite-mitre-finops.md). |
| PO-02 | RPO des pièces jointes en cas de perte de région | Arbitré (prompt 2) | Le §4 de [CLAUDE.md](../CLAUDE.md) distingue le RPO des données transactionnelles (≤ 1 s) de celui des objets binaires (≤ 15 min). Un message n'est jamais réputé plus durable que ses pièces jointes (NFR-RES-09, DEC-21). |
| PO-03 | Qualification SecNumCloud | Ouvert | Non visée : l'hébergement AWS est acté. Le chiffrement de bout en bout et la maîtrise des clés par KMS limitent l'exposition aux législations extraterritoriales. Arbitrage attendu du RSSI et de la direction juridique. |
| PO-04 | Durée de conservation du journal d'audit | Arbitré (prompt 2) | 365 jours, conservés comme paramètre de dimensionnement ; la conformité aux obligations de conservation des données de connexion reste à confirmer par le DPO. |
| PO-05 | Validation de la promotion PostgreSQL en moins de 10 s | Ouvert jusqu'à la campagne de chaos engineering | Objectif maintenu, budget non validé (NFR-RES-08). Si aucun réglage compatible avec la sûreté ne tient l'objectif, la décision actée n° 5 est réexaminée. |
| PO-06 | Protection contre les attaques volumétriques applicatives | Arbitré (prompt 4) | DEC-25 dans [04](04-securite-mitre-finops.md) : AWS Shield Standard sur les adresses Global Accelerator et chemin de repli pré-provisionné CloudFront et AWS WAF, activé par DNS en 10 min au plus ; AWS Shield Advanced non retenu (3 000 $ par mois, soit 2 764 € et 18 % du budget). |
| PO-07 | Garantie de capacité EC2 en région de reprise | Arbitré (prompt 4) | DEC-26 dans [04](04-securite-mitre-finops.md) : pas de réservation permanente, dont le coût atteindrait 1 519 € par mois pour la seule part critique ; pools Karpenter multi-familles Graviton et réservation demandée dès la déclaration de l'incident ; risque résiduel accepté et revu à chaque bascule réelle annuelle. |
| PO-08 | Tenue du budget de 15 000 € par mois | Arbitré (prompt 6) | Le scénario S2 de [04](04-securite-mitre-finops.md), §5.8, est retenu : 13 576 € d'infrastructure par mois (13 951 € si l'exercice d'A2 échoue), contre 15 739 € pour le socle S0. Arbitrages : A1 retenu à une occupation nominale sous 70 %, avec alertes à 70 %, extension à 75 % et seuil critique à 80 % ; A2 sous condition suspensive de l'exercice de reprise régionale ; P1 refusé provisoirement (PO-01) ; O-HIST retenu, intégré par DEC-29 avec l'exemption ciblée NFR-PERF-09 ; O-IDX sous réserve de la mesure du facteur d'index ; O-KTS sous réserve de la disponibilité générale du stockage hiérarchisé de Kafka. Le plafond de 15 000 € s'entend support AWS Business inclus (NFR-COST-02) : S2 s'établit à 14 803 € en coût complet. La tenue de ce plafond reste ouverte (PO-09). |
| PO-09 | Confirmation du tarif de support et tenue du plafond de 15 000 € support inclus | Ouvert, dépendance financière à lever avant la validation du budget de production | Le coût du support est estimé sur la grille publique du palier Business, non issue des relevés de prix ([04](04-securite-mitre-finops.md), §5.10). Coûts complets : S2 14 803 € (marge de 197 €) ; S2 sans A2 15 204 € (+204 €) ; S2 sans O-KTS 15 004 € (+4 €) ; S2 sans O-IDX ni O-KTS 15 075 € (+75 €). Action : recalculer S2 et S2 sans A2 sur le tarif réellement souscrit et sur les mesures de la phase 4 de [PLAN.md](../PLAN.md). Option à arbitrer, non retenue à ce stade : engagement de 3 ans sur les planchers de l'edge, des services et de Centrifugo une fois validés par les tests de charge (O-SP3, −329 € d'infrastructure), qui ramène S2 sans A2 à 14 852 €. En cas d'échec d'A2, les objectifs de résilience priment (§3.5 de [CLAUDE.md](../CLAUDE.md)) : le dépassement est porté à l'arbitrage, jamais compensé par une réduction de la capacité de reprise. |
