# 02 — Architectures couplées

| Attribut | Valeur |
| --- | --- |
| Statut | Livré (prompt 1) |
| Référentiel | [CLAUDE.md](../CLAUDE.md) |
| Documents liés | [README.md](../README.md), [01 — Cadrage et NFR](01-cadrage-et-nfr.md) |
| Identifiants introduits | `DEC-03` à `DEC-14`, `F-xx` (flux autorisés), `FX-xx` (flux interdits) |

Ce document décrit l'assemblage des composants. Il s'appuie sur les hypothèses `H-xx` et les exigences `NFR-xxx-xx` de [01 — Cadrage et NFR](01-cadrage-et-nfr.md). Le modèle de données, le partitionnement et les séquences détaillées relèvent de `docs/03-donnees-et-flux.md` (à venir) ; les contrats d'interface relèvent de `api/openapi.yaml` et `api/asyncapi.yaml` (prompt 3).

## 1. Clés de lecture

L'architecture se lit selon deux découpages orthogonaux.

- Les **plans couplés** P1 à P4 regroupent les composants par responsabilité : distribution, confiance, traitement, observation. Un même nœud Kubernetes peut héberger des composants de plusieurs plans.
- Les **plans d'accès** séparent les populations qui atteignent la plateforme : le plan **Public BYOD** pour les utilisateurs, le plan **Privé / Exploitation** pour les équipes d'exploitation. Ils n'ont aucun point d'entrée commun et aucune route de l'un vers les consoles de l'autre.

Le couplage entre plans est explicite et limité à quatre interfaces : P1 transmet à P3 des requêtes déjà authentifiées et autorisées par P2 ; P2 fournit à P3 les identités (SVID SPIFFE) et les clés (KMS) ; P3 émet vers P4 traces, métriques et journaux ; P4 agit sur P3 par la seule quarantaine réseau.

## 2. Vue d'ensemble

```mermaid
flowchart TB
    subgraph NET["Internet"]
        TERM["Terminaux BYOD<br/>web et mobile"]
        ADM["Poste d'administration dédié"]
    end

    subgraph P1["P1 Distribution et load balancing edge"]
        DNS["Route 53<br/>Anycast DNS, DNSSEC"]
        GA["Global Accelerator<br/>adresses IP anycast"]
        NLB["NLB<br/>TCP 443, UDP 443"]
        CIL["Cilium L4<br/>eBPF, Maglev"]
        ENV["Envoy L7<br/>TLS 1.3, HTTP/3, WAF"]
    end

    subgraph P2["P2 Authentification, chiffrement et ségrégation"]
        KC["Keycloak<br/>OAuth 2.1, PKCE, DPoP"]
        OPA["OPA<br/>autorisation contextuelle"]
        SPIRE["SPIRE<br/>identités SPIFFE, mTLS"]
        KMS["AWS KMS<br/>HSM FIPS 140-3 niveau 3"]
        WG["Passerelle WireGuard"]
        BAS["Bastion durci<br/>Suricata IDS/IPS"]
    end

    subgraph P3["P3 Services modulaires"]
        API["API REST<br/>messaging, sync, conversation,<br/>attachments, mls-directory, device-registry"]
        CENT["Centrifugo<br/>réception seule"]
        KAF[("Kafka<br/>msg, read_pointers")]
        WRK["Consommateurs<br/>messaging-writer, fanout-worker, push-worker"]
        RED[("Redis")]
        PG[("PostgreSQL<br/>Patroni")]
        S3[("S3<br/>pièces jointes")]
    end

    subgraph P4["P4 Journalisation et watchdog"]
        OTEL["OpenTelemetry Collector"]
        CH[("ClickHouse")]
        LOKI[("Loki")]
        FALCO["Falco eBPF"]
        WORM[("S3 Object Lock")]
    end

    TERM -->|"DNS"| DNS
    TERM -->|"HTTPS, HTTP/3, WSS"| GA
    GA --> NLB --> CIL --> ENV
    ENV -->|"ext_authz"| OPA
    ENV -->|"royaume public"| KC
    ENV -->|"REST"| API
    ENV -->|"WebSocket"| CENT
    API -->|"acks=all"| KAF
    API --> RED
    API --> PG
    KAF --> WRK
    WRK -->|"lots"| PG
    WRK -->|"publication"| CENT
    CENT --> RED
    TERM -->|"URL pré-signée"| S3
    ADM -->|"UDP 51820"| WG
    WG -->|"SSH"| BAS
    BAS -.->|"administration"| P3
    SPIRE -.->|"SVID"| P3
    KMS -.->|"clés de chiffrement"| P3
    P3 -.->|"OTLP"| OTEL
    OTEL --> CH
    OTEL --> LOKI
    OTEL -->|"audit"| WORM
    FALCO -.->|"quarantaine"| P3
```

## 3. Plans d'accès

### 3.1 Comparatif

| Critère | Plan Public BYOD | Plan Privé / Exploitation |
| --- | --- | --- |
| Population | Utilisateurs finaux (1 000 000 MAU) | Équipe d'exploitation nominative |
| Terminaux | Non maîtrisés : navigateurs et mobiles personnels | Postes d'administration dédiés, maîtrisés, porteurs d'un certificat de terminal |
| Point d'entrée | Adresses anycast Global Accelerator, TCP 443 et UDP 443 | Passerelle WireGuard, UDP 51820 |
| Authentification | OAuth 2.1 + PKCE (Keycloak, royaume `public`), jetons liés par DPoP | Certificat de terminal et MFA WebAuthn (Keycloak, royaume `ops`), puis clé WireGuard éphémère |
| Autorisation | OPA à l'edge, contrôle d'appartenance objet dans les services | Comptes à privilèges limités dans le temps sur le Bastion, rôles Kubernetes nominatifs |
| Ressources atteignables | Routes `/v1/*`, WebSocket Centrifugo, royaume Keycloak `public`, URL S3 pré-signées | API EKS privée, Grafana, console Keycloak, API REST Patroni, outils Kafka, consoles Centrifugo |
| Inspection | WAF Coraza dans Envoy, limitation de débit | Suricata en coupure sur le Bastion, enregistrement intégral des sessions |
| Journalisation | Traces et journaux OpenTelemetry, événements d'authentification | Idem, plus enregistrements de session scellés en WORM |

### 3.2 Plan Public BYOD

Le plan Public applique les principes de NIST SP 800-207. Envoy est le point d'application des politiques (PEP), OPA et Keycloak forment le point de décision (PDP).

| Principe NIST SP 800-207 | Mise en œuvre |
| --- | --- |
| Toutes les sources de données et services sont des ressources | Chaque route, canal et objet S3 fait l'objet d'une décision d'accès explicite ; aucune ressource n'est considérée comme interne par défaut. |
| Toutes les communications sont sécurisées quelle que soit leur localisation réseau | TLS 1.3 à l'extérieur, mTLS SPIFFE à l'intérieur (NFR-SEC-01, NFR-SEC-02). |
| L'accès est accordé par session | Jetons d'accès de 5 min au plus, liés à la clé DPoP du terminal ; jetons de souscription Centrifugo de courte durée. |
| L'accès est déterminé par une politique dynamique | OPA évalue l'identité, le terminal (enregistré, non révoqué), la version du client et les signaux de risque. |
| L'intégrité et la posture des actifs sont surveillées | Côté plateforme : Falco, Suricata, Hubble. Côté terminal non maîtrisé : version minimale du client imposée, révocation par terminal. |
| L'authentification et l'autorisation précèdent tout accès | Aucune route n'est servie sans décision OPA, hormis les points de terminaison d'authentification eux-mêmes. |
| L'état des actifs et des communications est collecté | Traces, journaux et flux réseau centralisés dans P4. |

Mesures propres aux terminaux non maîtrisés :

- clé DPoP générée par la WebCrypto API en mode non extractible : un jeton volé est inutilisable depuis un autre terminal ;
- IndexedDB chiffré en AES-256-GCM avec une clé non extractible ; la suppression de cette clé à la déconnexion ou à la révocation rend les données locales illisibles (effacement cryptographique) ;
- chaque terminal est une feuille distincte de l'arbre MLS : la révocation d'un terminal déclenche son retrait des groupes et un renouvellement des clés de groupe ;
- aucun contenu dans les notifications push, qui ne servent qu'à réveiller le terminal.

Risque résiduel assumé : un terminal dont le système est compromis pendant une session active expose les messages déchiffrés en mémoire. Aucune mesure côté serveur ne couvre ce cas ; la révocation limite la fenêtre d'exposition.

### 3.3 Plan Privé / Exploitation

```mermaid
flowchart LR
    ADM["Poste d'administration dédié<br/>certificat de terminal"]
    ENR["Portail d'enrôlement<br/>royaume Keycloak ops"]
    WG["Passerelle WireGuard"]
    BAS["Bastion durci<br/>enregistrement des sessions"]
    SUR["Suricata<br/>IPS en coupure"]
    EKS["API EKS<br/>point de terminaison privé"]
    GRAF["Grafana"]
    KCA["Console Keycloak"]
    PAT["API REST Patroni"]
    WORM[("S3 Object Lock")]

    ADM -->|"1. mTLS par certificat, MFA WebAuthn"| ENR
    ENR -->|"2. clé de pair éphémère, 8 h"| ADM
    ADM -->|"3. tunnel WireGuard, UDP 51820"| WG
    WG -->|"4. SSH 22 uniquement"| SUR
    SUR --> BAS
    BAS -->|"5. HTTPS 443"| EKS
    BAS --> GRAF
    BAS --> KCA
    BAS --> PAT
    BAS -.->|"enregistrements et alertes"| WORM
```

Séquence d'accès :

1. Le poste d'administration présente son certificat de terminal au portail d'enrôlement. Le portail est servi par la chaîne edge sur un nom d'hôte dédié qui exige l'authentification mutuelle TLS : sans certificat valide, la poignée de main échoue et aucune surface applicative n'est atteinte. L'opérateur s'authentifie ensuite par MFA WebAuthn sur le royaume Keycloak `ops`.
2. Le portail enregistre une clé publique WireGuard éphémère générée sur le poste, valable 8 h (une vacation d'exploitation), et la pousse sur la passerelle.
3. Le poste établit le tunnel WireGuard. La passerelle ne répond à aucun paquet non authentifié et reste invisible aux balayages.
4. Le tunnel ne donne accès qu'au port SSH du Bastion, à travers Suricata en coupure.
5. Depuis le Bastion, et uniquement depuis lui, l'opérateur atteint les consoles et API d'administration. Chaque session est enregistrée et exportée vers le journal WORM.

## 4. P1 — Distribution et load balancing edge

### 4.1 Composants

| Composant | Rôle | Configuration structurante |
| --- | --- | --- |
| Route 53 | Anycast DNS faisant autorité, signature DNSSEC | Enregistrements pointant vers les adresses Global Accelerator, TTL long (3 600 s) puisque la bascule régionale ne change pas les adresses |
| AWS Global Accelerator | Deux adresses IP anycast, entrée sur le réseau AWS au point de présence le plus proche, protection AWS Shield Standard | Groupes de points de terminaison dans les deux régions (DEC-02) ; répartition du trafic à 0 % sur la région de reprise hors bascule |
| Network Load Balancer | Répartition L4 vers les nœuds edge | Écouteurs TCP 443 et UDP 443 ; contrôles de santé toutes les 10 s |
| Cilium | Répartition L4 eBPF (remplacement de kube-proxy, accélération XDP) vers les pods Envoy, politiques réseau par identité | Hachage cohérent Maglev : l'ajout ou le retrait d'un pod Envoy ne redistribue qu'une fraction minimale des connexions longues |
| Envoy (edge) | Terminaison TLS 1.3 et HTTP/3, WAF, limitation de débit, appel d'autorisation OPA, routage vers les services et Centrifugo | Voir §4.2 |

### 4.2 Chaîne de traitement dans Envoy

Les filtres s'exécutent dans cet ordre ; une requête rejetée par un filtre n'atteint pas les suivants.

| Ordre | Filtre | Fonction |
| --- | --- | --- |
| 1 | Limitation des nouvelles connexions | Seau à jetons par écouteur, plafonnant le débit global à 5 000 nouvelles connexions/s (NFR-RES-05) |
| 2 | WAF Coraza, règles OWASP CRS | Inspection des en-têtes, de l'URI, des paramètres et de la structure JSON. Les champs portant du chiffré MLS sont exclus de l'inspection : leur contenu est opaque et générerait des faux positifs sans bénéfice |
| 3 | Limitation de débit locale | Par adresse IP source, avant toute authentification |
| 4 | `ext_authz` vers OPA | Vérification du jeton, de la preuve DPoP et du contexte (§5.4) |
| 5 | Limitation de débit globale | Par utilisateur et par terminal, compteurs dans Redis ; en-têtes `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` et `Retry-After` normalisés selon le référentiel |
| 6 | Routage | `/v1/*` vers les services, WebSocket vers Centrifugo, chemins du royaume `public` vers Keycloak |

L'adresse IP source du terminal doit être préservée jusqu'à Envoy pour les filtres 1 et 3. Le mécanisme (préservation native de Global Accelerator ou PROXY protocol v2 sur le NLB) est validé par test en phase 1, en particulier pour le trafic QUIC sur UDP.

### DEC-03 — Chaîne d'entrée Route 53, Global Accelerator, NLB, Cilium, Envoy, sans CDN

Décision : le trafic du plan Public suit la chaîne Route 53, Global Accelerator, NLB, Cilium, Envoy. Aucun CDN ni pare-feu applicatif managé n'est placé en amont : ni CloudFront ni AWS WAF ne figurent sur le chemin.

| Axe | Justification |
| --- | --- |
| Latence | L'entrée sur le réseau AWS se fait au point de présence le plus proche, ce qui réduit la gigue du segment L1. La terminaison TLS a lieu une seule fois, dans Envoy, ce qui laisse 10 ms au segment L2. |
| Sécurité | Shield Standard couvre les attaques volumétriques L3 et L4 sur les adresses anycast ; la surface exposée se limite à TCP 443 et UDP 443 (NFR-SEC-05). La bascule régionale ne dépend pas des caches DNS. |
| FinOps | Une facturation à la requête deviendrait le premier poste de dépense. Au tarif public d'AWS WAF de 0,6 $ par million de requêtes, 20 000 req/s (H-16) maintenues tout le mois coûteraient 0,6 × 20 000 × 2,6 × 10⁶ s / 10⁶ ≈ 31 000 $ ; avec le rapport pic/moyenne de 6 retenu en H-07, la dépense reste d'environ 5 200 $ par mois, soit plus du tiers du budget, avant tout coût de CDN. Le WAF embarqué ne coûte que du calcul Graviton. |
| Complexité d'implémentation | La chaîne de règles WAF et la terminaison TLS sont à exploiter en propre (mise à jour des règles CRS, renouvellement des certificats par cert-manager). Ce coût est accepté en contrepartie de la maîtrise de HTTP/3 de bout en bout. |

Alternatives écartées : CloudFront avec AWS WAF (HTTP/3 terminé au CDN, coût à la requête) ; Application Load Balancer (pas de HTTP/3 ni de compatibilité avec la répartition Maglev en aval).

### DEC-04 — Terminaison TLS 1.3 et HTTP/3 dans Envoy, WebSocket sur TCP

Décision : Envoy termine TLS 1.3 (suites `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`, certificats ECDSA P-256) et sert HTTP/3, HTTP/2 et HTTP/1.1. Le 0-RTT est désactivé. Les routes REST et le long-polling sont servis en HTTP/3 lorsque le client le permet ; le WebSocket reste sur TCP (mise à niveau HTTP/1.1 ou HTTP/2 selon la RFC 8441), le transport WebSocket sur HTTP/3 n'étant pas suffisamment pris en charge par les navigateurs.

| Axe | Justification |
| --- | --- |
| Latence | QUIC supprime le blocage en tête de ligne et conserve la connexion lors d'un changement de réseau mobile, ce qui évite une nouvelle poignée de main et protège le budget L1. |
| Sécurité | Le 0-RTT exposerait les requêtes à un rejeu ; l'en-tête `Idempotency-Key` ne protège que `POST /v1/messages` et non les autres routes. TLS 1.3 seul supprime les suites et les mécanismes de renégociation obsolètes. |
| FinOps | Aucun coût de licence ; le surcoût CPU de QUIC est absorbé par les nœuds Graviton. |
| Complexité d'implémentation | Deux piles de transport à exploiter (TCP et UDP) ; le repli de HTTP/3 vers HTTP/2 est natif côté navigateur. |

### 4.3 Protections contre l'effet de troupeau

La perte d'un nœud Centrifugo ou d'une AZ provoque une vague de reconnexions. La fenêtre de reconnexion est dimensionnée à partir du plafond de 5 000 nouvelles connexions/s : 150 000 connexions / 5 000 = 30 s pour une reconnexion totale, 50 000 / 5 000 = 10 s après perte d'une AZ (NFR-RES-05).

| Couche | Protection |
| --- | --- |
| Terminal | Attente exponentielle avec gigue complète (base 1 s, facteur 2, plafond 30 s) ; respect de `Retry-After` ; reprise Centrifugo depuis la dernière position connue avant tout recours à `GET /v1/sync` |
| Envoy | Plafond de nouvelles connexions (§4.2) ; gestionnaire de surcharge (mémoire, connexions actives) ; budgets de nouvelles tentatives limités à 20 % des requêtes actives ; disjoncteurs par service amont |
| Centrifugo | Historique de canal conservé 120 s dans Redis : le plafond d'attente de 30 s autorise deux tentatives manquées, soit 60 s, avec une marge de 100 % ; au-delà, le terminal se resynchronise par `GET /v1/sync` |
| Services | Coalescence des lectures de cache concurrentes sur une même clé ; durées de vie de cache avec gigue pour éviter les expirations simultanées |

### 4.4 Délestage

Le délestage est piloté par le lag du topic `msg`, mesuré comme le maximum sur les groupes de consommateurs `fanout-worker` et `messaging-writer`. Un contrôleur de délestage publie le niveau courant dans la configuration dynamique d'Envoy et des services. Chaque niveau cumule les actions des niveaux inférieurs.

| Niveau | Seuil de lag | Équivalent au débit nominal | Actions | Sortie |
| --- | --- | --- | --- | --- |
| N1 | 10 000 messages | 2 s | Consommateurs au maximum de réplicas KEDA ; priorité de consommation au topic `msg` sur `read_pointers` ; `StatusUpdate` regroupés | Lag < 5 000 pendant 60 s |
| N2 | 50 000 messages | 10 s | `POST /v1/delivery-acks` et `PUT /v1/conversations/{conversation_id}/read-pointer` refusés en 429 avec `Retry-After` ; les pointeurs étant monotones, le terminal les renvoie plus tard sans perte ; notifications push différées | Lag < 25 000 pendant 60 s |
| N3 | 200 000 messages | 40 s | Admission de `POST /v1/messages` plafonnée au débit nominal de 5 000 msg/s, excédent refusé en 429 avec `Retry-After` ; priorité aux conversations à deux sur les groupes | Lag < 100 000 pendant 60 s |

Les seuils de sortie à 50 % des seuils d'entrée introduisent une hystérésis qui évite les oscillations entre niveaux.

### DEC-05 — Délestage gradué piloté par le lag Kafka

Décision : le lag Kafka est le signal unique de délestage, et chaque niveau sacrifie d'abord ce qui est rattrapable sans perte (statuts, pointeurs) avant de toucher à l'acceptation des messages.

| Axe | Justification |
| --- | --- |
| Latence | Le lag mesure directement le retard de diffusion, donc l'écart au budget de bout en bout ; agir dès 2 s de retard (N1) protège la latence des messages au détriment des statuts. |
| Sécurité | Le plafonnement de l'admission (N3) borne aussi l'effet d'une inondation applicative qui aurait franchi la limitation de débit par utilisateur. |
| FinOps | Le délestage évite de dimensionner la flotte pour des pics rares : la capacité installée reste à 7 500 msg/s (H-06). |
| Complexité d'implémentation | Un seul signal, déjà exposé pour KEDA, et des actions de configuration sans code spécifique par niveau, hormis le contrôleur. |

## 5. P2 — Authentification, chiffrement et ségrégation

### 5.1 Domaines de confiance

| Domaine | Ce qui est authentifié | Mécanisme | Ancre de confiance |
| --- | --- | --- | --- |
| Utilisateur et terminal | La personne et le terminal qu'elle utilise | OAuth 2.1 + PKCE, jeton d'accès lié par DPoP | Keycloak, clés de signature dans KMS |
| Charge de travail | Le service qui émet ou reçoit un appel interne | mTLS avec SVID X.509 SPIFFE | Autorité SPIRE, clé de signature dans KMS |
| Données au repos | L'accès aux volumes, objets et sauvegardes | Chiffrement par enveloppe | AWS KMS, HSM FIPS 140-3 niveau 3 |
| Contenu des messages | L'émetteur et les membres légitimes d'une conversation | MLS (RFC 9420) | Credentials MLS des terminaux, validés par `mls-directory` |
| Exploitation | L'opérateur et son poste | Certificat de terminal, MFA WebAuthn, WireGuard | Autorité de certification d'exploitation, royaume Keycloak `ops` |

### 5.2 Chiffrement des flux externes

- TLS 1.3 exclusivement (RFC 8446), suites et certificats définis par DEC-04, 0-RTT désactivé.
- HSTS avec préchargement sur tous les noms d'hôte publics.
- Certificats publics renouvelés automatiquement par cert-manager (ACME), au plus tard 30 jours avant expiration.

### 5.3 Identité des utilisateurs et des terminaux

- Keycloak porte deux royaumes étanches : `public` pour les utilisateurs, `ops` pour l'exploitation. Envoy ne route vers Keycloak que les chemins du royaume `public` et les ressources statiques de connexion ; la console d'administration et le royaume `ops` ne sont pas routés sur le plan Public (le portail d'enrôlement est le seul accès au royaume `ops`, sous mTLS).
- Clients publics (application web et PWA) : OAuth 2.1, code d'autorisation avec PKCE (`S256`), sans secret client.
- Jetons d'accès de 5 min au plus, liés à la clé DPoP du terminal par la revendication `cnf.jkt` ; jetons de rafraîchissement à rotation, également liés par DPoP.
- `device-registry` enregistre chaque terminal et l'empreinte de sa clé DPoP ; la révocation d'un terminal invalide ses jetons de rafraîchissement et provoque son retrait des groupes MLS.

### 5.4 Autorisation

OPA est déployé en conteneur adjacent à chaque pod Envoy edge et interrogé en gRPC local. Il vérifie :

- la signature et la validité du jeton d'accès ;
- la preuve DPoP : signature, `htm`, `htu`, `iat`, `ath` et correspondance avec `cnf.jkt` ; la protection contre le rejeu combine un nonce serveur (`DPoP-Nonce`, RFC 9449 §8) et une fenêtre d'acceptation de `iat` ;
- le statut du terminal (enregistré, non révoqué) et la version minimale du client ;
- la portée du jeton au regard de la route demandée.

Les politiques sont versionnées dans un dépôt, signées et distribuées sous forme de bundles. Le budget de décision est de 5 ms au p99 (segment L3).

### DEC-06 — Autorisation en deux étages

Décision : OPA prend à l'edge les décisions contextuelles indépendantes des objets métier (identité, terminal, portée, risque). Le contrôle d'appartenance à une conversation et les autorisations par objet (OWASP API1:2023, Broken Object Level Authorization) sont réalisés dans chaque service, qui connaît ses propres invariants.

| Axe | Justification |
| --- | --- |
| Latence | La décision OPA est locale (adjacente à Envoy) et sans appel réseau ; le contrôle d'appartenance s'appuie sur le cache Redis du service, dans le budget de 5 ms de L4. |
| Sécurité | Défense en profondeur : une requête doit franchir deux décisions indépendantes. Un service n'accorde jamais l'accès sur la seule foi d'un en-tête posé par Envoy, mais revérifie l'identité portée par le jeton. |
| FinOps | Aucune réplication des données d'appartenance vers OPA, ce qui éviterait un flux de synchronisation dédié. |
| Complexité d'implémentation | Les règles d'appartenance restent dans le code du contexte BC-02 et de ses clients, testables unitairement ; OPA conserve un jeu de politiques court et stable. |

Alternative écartée : autorisation entièrement dans OPA avec données d'appartenance répliquées (volumétrie de 500 membres par groupe, cohérence difficile à garantir lors des retraits de membres).

### 5.5 Identité des charges de travail

- Domaine de confiance SPIFFE unique par environnement et par région ; identités de la forme `spiffe://<domaine>/ns/<espace de noms>/sa/<compte de service>`.
- Serveur SPIRE en 3 réplicas (un par AZ), clé de l'autorité de certification conservée dans KMS ; attestation des nœuds par l'identité d'instance EC2 et par jeton de compte de service Kubernetes ; attestation des charges de travail par espace de noms et compte de service.
- SVID X.509 d'une durée de vie de 1 h, renouvelés à mi-vie (NFR-SEC-02).

### DEC-07 — mTLS par proxy adjacent Envoy alimenté par SPIRE, TLS natif pour les protocoles de données

Décision : les appels HTTP et gRPC entre services passent par un proxy Envoy adjacent à chaque pod, qui obtient ses SVID auprès de l'agent SPIRE par l'API SDS et applique une politique d'autorisation par identité SPIFFE. Les clients Kafka et PostgreSQL utilisent TLS en natif avec les SVID déposés et renouvelés par `spiffe-helper`, faute de pouvoir faire transiter ces protocoles par un proxy générique. Redis (ElastiCache, hors cluster) est accédé en TLS avec authentification par liste de contrôle d'accès ; c'est la seule exception au mTLS SPIFFE, justifiée par DEC-11.

| Axe | Justification |
| --- | --- |
| Latence | Le proxy local ajoute de l'ordre de 1 ms par saut, absorbé par les budgets L4 et L6 ; les protocoles de données n'ont pas de saut supplémentaire. |
| Sécurité | Identité cryptographique par charge de travail, rotation horaire sans intervention, politique d'autorisation indépendante de l'adressage IP ; l'autorité racine ne quitte pas le HSM KMS. |
| FinOps | Le proxy adjacent consomme de l'ordre de 0,1 vCPU et 100 Mio par pod ; pour la soixantaine de pods applicatifs visée, le surcoût reste marginal à l'échelle du budget. |
| Complexité d'implémentation | Intégration SPIRE et Envoy documentée par les deux projets ; aucune gestion de certificats dans le code Node.js pour HTTP et gRPC. La gestion des SVID par fichier pour Kafka et PostgreSQL impose un rechargement à chaud des certificats dans les clients. |

Alternatives écartées : mode ambient d'Istio (autorité de certification propre, intégration SPIRE moins éprouvée) ; authentification mutuelle Cilium (chiffrement délégué à WireGuard au niveau nœud, sans mTLS de bout en bout entre charges de travail) ; mTLS implémenté dans chaque service (rotation des certificats dupliquée dans onze bases de code).

### 5.6 Gestion des clés

| Usage | Clé KMS | Algorithme de données |
| --- | --- | --- |
| Volumes EBS PostgreSQL, Kafka, etcd | Une clé par cluster de données | AES-256, chiffrement EBS géré par KMS |
| Compartiment S3 des pièces jointes | Clé dédiée | SSE-KMS, AES-256-GCM (en plus du chiffrement de bout en bout par le terminal) |
| Compartiment S3 Object Lock du journal d'audit | Clé dédiée dans le compte de journalisation | SSE-KMS, AES-256-GCM |
| Autorité SPIRE, signature des jetons Keycloak, DNSSEC | Clés de signature asymétriques non exportables | ECDSA P-256 |
| Secrets applicatifs | Clé dédiée | Chiffrement des secrets Kubernetes au repos |

Toutes les clés symétriques bénéficient de la rotation annuelle automatique de KMS. Les appels à KMS passent par un point de terminaison VPC.

### 5.7 Accès d'exploitation

- Passerelle WireGuard : deux instances Graviton dans deux AZ, seul composant du plan Privé joignable depuis Internet (UDP 51820). WireGuard n'authentifie que par clés publiques ; l'exigence d'authentification par certificat et MFA est donc portée par le portail d'enrôlement, qui délivre des clés de pair éphémères de 8 h (§3.3).
- Bastion durci : système configuré selon le guide de l'ANSSI pour GNU/Linux au niveau renforcé et selon les recommandations de l'ANSSI relatives à l'administration sécurisée des systèmes d'information. Aucune sortie vers Internet, comptes nominatifs à privilèges temporaires, enregistrement intégral des sessions SSH et `kubectl`, export des enregistrements vers le journal WORM.
- Suricata : en coupure (mode IPS) sur les interfaces d'entrée et de sortie du Bastion ; jeux de règles publics et règles propres (balayage latéral, tunnel SSH détourné, exfiltration) ; blocage pour les signatures de haute confiance, alerte pour les autres ; événements transmis à P4.
- Bris de glace : un compte d'urgence par environnement, scellé, dont l'usage déclenche une alerte immédiate et exige une double validation.

### DEC-08 — WireGuard à clés éphémères et Bastion inspecté par Suricata

Décision : l'accès d'exploitation enchaîne un portail d'enrôlement sous mTLS et MFA, un tunnel WireGuard à clé éphémère limité au port SSH du Bastion, puis un Bastion durci inspecté en coupure par Suricata. Cette décision sera formalisée par `adr/003-segregation-vpn-wireguard-bastion-suricata.md` (prompt 4).

| Axe | Justification |
| --- | --- |
| Latence | Sans incidence sur le plan Public ; la latence de WireGuard dans le noyau est négligeable pour l'exploitation. |
| Sécurité | Aucune console n'est exposée (NFR-SEC-05) ; la passerelle est muette pour un attaquant sans clé ; une clé volée expire en 8 h au plus ; chaque action est attribuée à une personne et enregistrée. |
| FinOps | Deux petites instances pour WireGuard et deux pour le Bastion ; Suricata et WireGuard sont des logiciels libres. |
| Complexité d'implémentation | Le portail d'enrôlement est un composant à construire ou à adopter ; la gestion des règles Suricata et la revue des enregistrements sont des tâches récurrentes à intégrer au fonctionnement de l'équipe d'exploitation. |

Alternatives écartées : AWS Client VPN (authentification par certificat et SAML, mais coût horaire par connexion et absence d'inspection en coupure maîtrisée) ; AWS Systems Manager Session Manager seul (pas d'inspection réseau par Suricata, dépendance forte à l'IAM pour l'ensemble des accès).

## 6. P3 — Services modulaires client et backend

### 6.1 Services backend

Tous les services sont écrits en Node.js/TypeScript, empaquetés en images ARM64 et déployés sur EKS. Le découpage suit DEC-01.

| Unité | Bounded context | Interfaces exposées | Dépendances | Signal d'autoscaling KEDA |
| --- | --- | --- | --- | --- |
| `messaging-api` | BC-03 | `POST /v1/messages` | Redis, Kafka (`msg`), `conversation-api` | Requêtes par seconde |
| `messaging-writer` | BC-03 | Aucune (consommateur) | Kafka (`msg`), PostgreSQL | Lag du groupe de consommateurs |
| `sync-api` | BC-04 | `GET /v1/sync`, `POST /v1/delivery-acks`, `PUT /v1/conversations/{conversation_id}/read-pointer`, émission des jetons de souscription Centrifugo | PostgreSQL, Redis, Kafka (`read_pointers`) | Requêtes par seconde et requêtes de long-polling en attente |
| `fanout-worker` | BC-04 | Aucune (consommateur) | Kafka (`msg`, `read_pointers`), Centrifugo, PostgreSQL (pointeurs) | Lag du groupe de consommateurs |
| `conversation-api` | BC-02 | API de gestion des conversations et des membres ; API interne d'appartenance | PostgreSQL, Redis | Requêtes par seconde |
| `mls-directory` | BC-05 | Publication et retrait de KeyPackages | PostgreSQL | Requêtes par seconde |
| `device-registry` | BC-01 | Enregistrement et révocation des terminaux | PostgreSQL, Keycloak | Requêtes par seconde |
| `attachments-api` | BC-06 | `POST /v1/attachments/presigned-url`, `GET /v1/attachments/{attachment_id}/download-url` | S3, `conversation-api` | Requêtes par seconde |
| `attachments-janitor` | BC-06 | Aucune (tâche planifiée horaire) | S3, PostgreSQL | Planification |
| `push-worker` | BC-07 | Aucune (consommateur) | Kafka (`msg`), Web Push, APNs, FCM | Lag du groupe de consommateurs |
| `admin-api` | BC-09 | API d'administration, plan Privé uniquement | PostgreSQL, Keycloak | Aucun (2 réplicas fixes) |

Pièces jointes (décision actée n° 9) : `attachments-api` contrôle la taille déclarée (100 Mio au plus), le type déclaré et l'appartenance avant d'émettre une URL de téléversement valable 300 s. Le caractère à usage unique est obtenu par une clé d'objet aléatoire et une écriture conditionnelle (`If-None-Match: *`) incluse dans la signature : une seconde écriture sur la même clé est refusée par S3. Le message MLS qui référence la pièce jointe déclare son `attachment_id` dans ses métadonnées en clair, ce qui permet au serveur de marquer l'objet comme référencé sans accéder au contenu. `attachments-janitor` supprime toutes les heures les objets non référencés depuis plus de 24 h ; une règle de cycle de vie S3 à 2 jours sert de filet de sécurité, la granularité journalière des règles de cycle de vie ne permettant pas de tenir seule le délai de 24 h.

### 6.2 Temps réel

| Canal | Contenu | Contrôle d'accès |
| --- | --- | --- |
| `personal:#{user_id}` | Événements propres à l'utilisateur, dont `ReadPointer` pour la synchronisation entre ses terminaux | Le séparateur `#` active la restriction native de Centrifugo : seul l'utilisateur dont l'identifiant figure après `#` peut s'abonner |
| `conversation:{conversation_id}` | `NewMessage`, `StatusUpdate` | Jeton de souscription signé, émis par `sync-api` après contrôle d'appartenance ; désabonnement forcé par l'API serveur lors du retrait d'un membre |

### DEC-09 — Centrifugo en réception seule, moteur Redis

Décision : Centrifugo est la passerelle WebSocket (RFC 6455). La publication par les clients est désactivée sur tous les espaces de noms : les terminaux envoient exclusivement par `POST /v1/messages` (décision actée n° 2). `fanout-worker` publie par l'API serveur gRPC de Centrifugo. Le moteur Redis assure la diffusion entre nœuds Centrifugo et conserve un historique de 120 s et de 100 publications au plus par canal, aligné sur la borne `limit` ≤ 100 de `GET /v1/sync`. Cette décision sera formalisée par `adr/002-centrifugo-vs-custom-ws.md` (prompt 4).

| Axe | Justification |
| --- | --- |
| Latence | Centrifugo, écrit en Go, diffuse vers des dizaines de milliers de connexions par nœud ; le segment L7 dispose de 15 ms. La reprise par historique évite une resynchronisation complète après une coupure brève. |
| Sécurité | Un canal en réception seule ne peut servir à injecter des messages hors du chemin contrôlé (WAF, OPA, idempotence, journalisation). Les canaux de conversation exigent un jeton de souscription. |
| FinOps | 150 000 connexions réparties sur 6 nœuds (2 par AZ) représentent 25 000 connexions par nœud, et 37 500 après perte d'une AZ : la flotte reste réduite. L'historique occupe 5 000 msg/s × 120 s × 1 Ko = 600 Mo dans Redis. |
| Complexité d'implémentation | Produit mature, protocole client et SDK JavaScript fournis ; la passerelle n'a pas à être développée ni maintenue. |

### 6.3 Données à état

| Composant | Déploiement | Garanties |
| --- | --- | --- |
| Kafka | Opérateur Strimzi, mode KRaft, 3 brokers au moins (un par AZ) sur un groupe de nœuds dédié, volumes EBS gp3 | Voir l'extrait ci-dessous |
| PostgreSQL | Patroni en StatefulSet sur un groupe de nœuds dédié, 3 membres (un par AZ), DCS etcd dédié à 3 membres ; deux clusters : `pg-messages` (messages, pointeurs) et `pg-core` (conversations, terminaux, KeyPackages, Keycloak, SPIRE) | Réplication synchrone stricte, promotion < 10 s, archivage WAL vers S3 |
| Redis | Amazon ElastiCache, moteur Redis OSS, mode cluster, Multi-AZ | Données non autoritatives (DEC-11) |
| S3 | Compartiments par usage, blocage de l'accès public, SSE-KMS | Réplication inter-régions vers la région de reprise |

Configuration Kafka imposée par la décision actée n° 3 :

```properties
# Producteur (messaging-api, sync-api)
acks=all
enable.idempotence=true
linger.ms=2

# Création des topics msg et read_pointers
replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false

# Brokers : lecture depuis le réplica de la même AZ
broker.rack=<identifiant de l'AZ>
replica.selector.class=org.apache.kafka.common.replica.RackAwareReplicaSelector
```

Budget de promotion PostgreSQL (décision actée n° 5) :

| Étape | Budget |
| --- | --- |
| Détection de la perte du primaire (expiration du verrou de leader dans etcd) | ≤ 6 s |
| Promotion du réplica synchrone | ≤ 2 s |
| Réacheminement des connexions vers le nouveau primaire | ≤ 2 s |
| Total | < 10 s |

Les temporisations par défaut de Patroni (verrou de 30 s) ne permettent pas cet objectif. Le réglage de `ttl`, `loop_wait` et `retry_timeout` doit être vérifié contre les bornes de validation de la version de Patroni retenue, puis mesuré par le test du scénario S-03 ; le mode `failsafe_mode` évite qu'une indisponibilité passagère d'etcd n'entraîne la rétrogradation du primaire. Si ces bornes interdisent une détection en 6 s, la décision actée n° 5 devra être réexaminée.

### DEC-10 — Kafka et PostgreSQL auto-hébergés sur des nœuds EKS dédiés

Décision : Kafka (Strimzi, KRaft) et PostgreSQL (Patroni) sont exploités sur des groupes de nœuds EKS Graviton dédiés, isolés par taints et par politiques Cilium. Le DCS de Patroni est un cluster etcd propre, indépendant du plan de contrôle EKS.

| Axe | Justification |
| --- | --- |
| Latence | Lecture depuis le réplica de la même AZ pour les consommateurs Kafka ; promotion PostgreSQL < 10 s, hors de portée des offres managées dont la bascule se compte en dizaines de secondes. |
| Sécurité | Brokers et bases font confiance au bundle SPIFFE : l'authentification mutuelle par SVID s'applique aussi aux données, ce que les offres managées ne permettent qu'avec une autorité de certification AWS dédiée. |
| FinOps | Instances Graviton et volumes gp3 sans surcoût de service managé ; la réplication synchrone stricte ne bloque pas les clients, puisque l'acquittement a lieu dans Kafka (log-first) et que `messaging-writer` absorbe une suspension temporaire des écritures. |
| Complexité d'implémentation | Exploitation en propre de deux systèmes à état, compensée par des opérateurs éprouvés et par la séparation du DCS, qui évite qu'un incident du plan de contrôle EKS ne déclenche une bascule de base de données. Les procédures de mise à jour et de reprise sont exercées dès la phase 2. |

Alternatives écartées : Amazon MSK (authentification mutuelle limitée à AWS Private CA, MirrorMaker 2 non piloté par le même opérateur) ; Amazon RDS ou Aurora (contraire à la décision actée n° 5, bascule plus lente que l'objectif).

### DEC-11 — Redis managé et non autoritatif

Décision : Redis est fourni par Amazon ElastiCache et ne porte que des données reconstructibles : cache d'appartenance, voie rapide de l'idempotence (24 h), compteurs de limitation de débit, nonces DPoP, moteur et historique Centrifugo. Aucune donnée n'y est la référence.

| Axe | Justification |
| --- | --- |
| Latence | Accès sous la milliseconde depuis les services, nécessaire pour tenir les 5 ms de L4. |
| Sécurité | La perte ou la purge de Redis n'entraîne ni perte de message ni contournement d'un contrôle : l'idempotence est garantie en dernier ressort par une contrainte d'unicité dans PostgreSQL, et l'autorisation revient à l'API de `conversation-api`. |
| FinOps | Volume borné : 72 000 000 clés d'idempotence par jour (H-07) × 100 octets ≈ 7,2 Go, plus 600 Mo d'historique Centrifugo ; un service managé sur instances Graviton évite d'exploiter un troisième système à état. |
| Complexité d'implémentation | Aucune exploitation de la haute disponibilité Redis ; le mode dégradé consiste à contourner le cache, ce qui se teste simplement. |

### 6.4 Client offline-first

| Composant | Exécution | Responsabilité |
| --- | --- | --- |
| Interface React/MobX | Fil principal | Rendu, état d'affichage observable, aucune opération réseau ni cryptographique |
| Sync Engine | Web Worker dédié | Connexion Centrifugo, repli en long-polling, `GET /v1/sync`, file d'émission, accusés de remise et pointeur de lecture, déchiffrement et chiffrement MLS (bibliothèque compilée en WebAssembly, choisie en phase 1) |
| Stockage local | IndexedDB | Messages, conversations, état MLS et file d'émission, chiffrés en AES-256-GCM par une clé WebCrypto non extractible |
| Service Worker | Navigateur | Réception Web Push, cache de l'application pour le démarrage hors ligne |

Coordination entre onglets : un seul onglet par profil de navigateur détient la connexion WebSocket, désigné par l'API Web Locks ; les autres onglets reçoivent les événements par `BroadcastChannel`. Le nombre de connexions reste ainsi égal au nombre de terminaux, base du dimensionnement à 150 000 connexions.

File d'émission : chaque message rédigé reçoit un `client_msg_id` UUIDv7 et est inscrit dans IndexedDB avant toute tentative réseau. Le Sync Engine rejoue `POST /v1/messages` avec le même en-tête `Idempotency-Key` jusqu'à obtenir un `msg_id`, selon l'attente exponentielle du §4.3.

### DEC-12 — Sync Engine en Web Worker et stockage local chiffré

Décision : toute la logique réseau, cryptographique et de synchronisation du client s'exécute dans un Web Worker, l'interface ne recevant que des objets déchiffrés destinés à l'affichage. Le stockage local est chiffré par une clé non extractible.

| Axe | Justification |
| --- | --- |
| Latence | Le déchiffrement MLS et les écritures IndexedDB ne bloquent pas le fil d'interface (NFR-PERF-06) ; le démarrage hors ligne lit directement le stockage local (NFR-PERF-07). |
| Sécurité | Une clé non extractible ne peut être exfiltrée par un script injecté, et sa suppression rend les données illisibles. Le modèle de menace couvre la récupération des fichiers du profil après déconnexion, pas un terminal compromis en cours de session (risque résiduel du §3.2). |
| FinOps | L'onglet leader divise le nombre de connexions par le nombre d'onglets ouverts ; la file locale lisse les rafales de reconnexion. |
| Complexité d'implémentation | La frontière entre Worker et interface impose un protocole de messages interne, à spécifier dans `docs/03-donnees-et-flux.md` (à venir) ; les API Web Locks et `BroadcastChannel` sont disponibles sur les navigateurs de NFR-COMP-01. |

## 7. P4 — Journalisation et watchdog

### 7.1 Télémétrie

| Étape | Composant | Configuration |
| --- | --- | --- |
| Instrumentation | SDK OpenTelemetry dans chaque service et dans Envoy ; en-tête `traceparent` propagé dans les en-têtes HTTP et les enregistrements Kafka | NFR-OBS-01 |
| Collecte | Collector en DaemonSet (agent) puis en déploiement central (passerelle) | Échantillonnage en queue dans la passerelle : 100 % des erreurs et des traces > 200 ms, 1 % des autres (NFR-OBS-02) |
| Stockage | ClickHouse pour les traces et les métriques, Loki pour les journaux | Volumes chiffrés par KMS, accès en lecture depuis Grafana uniquement |
| Restitution | Grafana, sur le plan Privé | Tableaux SLO, alertes de combustion du budget d'erreur |

### 7.2 Watchdog Falco

Falco s'exécute en DaemonSet avec la sonde eBPF moderne sur tous les nœuds. Les alertes sont transmises par Falcosidekick à Falco Talon, qui applique la réponse : étiquetage du pod suspect par `quarantine=true`, ce qui active une politique Cilium préinstallée refusant tout trafic entrant et sortant pour cette étiquette. Le pod est conservé pour analyse et n'est pas supprimé.

| Étape | Budget |
| --- | --- |
| Événement noyau capté par eBPF et évalué par une règle Falco | 100 ms |
| Transmission Falcosidekick vers Falco Talon | 200 ms |
| Étiquetage du pod par l'API Kubernetes | 500 ms |
| Calcul de la nouvelle identité Cilium et mise à jour des tables eBPF | 700 ms |
| Total | 1,5 s |
| Marge sur l'objectif de 2 s | 0,5 s |

Le délai de calcul d'identité Cilium dépend du nombre d'étiquettes retenues pour l'identité ; la configuration restreint ces étiquettes à un jeu minimal afin de tenir le budget. Le respect de l'objectif est mesuré chaque mois (NFR-SEC-07).

### DEC-13 — Réponse automatique par quarantaine réseau plutôt que par suppression du pod

Décision : la réponse automatique à une détection Falco de sévérité critique est l'isolement réseau du pod par étiquette et politique Cilium préinstallée ; la suppression du pod reste une décision humaine prise après collecte des preuves.

| Axe | Justification |
| --- | --- |
| Latence | Mise à jour de tables eBPF, sans redémarrage ni reprogrammation du nœud ; budget de 1,5 s inférieur à l'objectif de 2 s. |
| Sécurité | L'attaquant perd immédiatement tout moyen de communication, y compris de sortie, tandis que la mémoire et le système de fichiers du conteneur restent disponibles pour l'analyse (ISO/IEC 27001, mesure 5.28). |
| FinOps | Aucun outillage commercial ; les pods en quarantaine sont remplacés par l'autoscaling, le surcoût est limité à la durée de l'analyse. |
| Complexité d'implémentation | Les règles Falco doivent être ajustées pour limiter les faux positifs, chaque faux positif retirant un pod du service ; un mode alerte seule est appliqué pendant les deux premières semaines de chaque nouvelle règle. |

### 7.3 Journal d'audit

Le journal d'audit regroupe les événements d'authentification Keycloak, les actions de `admin-api`, les journaux d'audit Kubernetes, les alertes Falco et Suricata et les enregistrements de session du Bastion. Il est exporté vers un compartiment S3 Object Lock en mode conformité, situé dans un compte AWS de journalisation distinct, avec une rétention de 365 jours (NFR-OBS-04, PO-04).

### DEC-14 — Journal d'audit WORM séparé des journaux opérationnels

Décision : les journaux opérationnels (Loki, ClickHouse) et le journal d'audit suivent deux chaînes distinctes. Seul le journal d'audit est scellé en WORM, dans un compte AWS dédié auquel aucun rôle du compte de production ne peut écrire autrement qu'en ajout.

| Axe | Justification |
| --- | --- |
| Latence | Sans incidence sur le chemin critique ; l'export d'audit est asynchrone. |
| Sécurité | Un attaquant disposant des droits d'administration en production ne peut ni modifier ni supprimer les traces de son activité ; le mode conformité interdit toute suppression avant échéance, y compris par le compte racine. |
| FinOps | Le WORM ne porte que le volume d'audit, très inférieur au volume des journaux opérationnels, dont la rétention reste courte et ajustable. |
| Complexité d'implémentation | Loki compacte et supprime ses fragments ; placer ses données sous Object Lock en mode conformité bloquerait ces opérations. Deux chaînes distinctes évitent ce conflit. |

## 8. Topologie réseau

Chaque région dispose d'un VPC réparti sur 3 AZ. Les sous-réseaux sont déclinés par AZ.

| Sous-réseau | Contenu | Accès entrant autorisé |
| --- | --- | --- |
| Public | Interfaces du NLB, passerelles NAT, passerelles WireGuard | Internet : TCP 443 et UDP 443 vers le NLB, UDP 51820 vers WireGuard |
| Edge | Nœuds Envoy edge et OPA | Depuis le NLB |
| Applicatif | Services, Centrifugo, Keycloak, serveurs SPIRE | Depuis les nœuds edge et le Bastion |
| Données | Kafka, PostgreSQL, etcd, ElastiCache, ClickHouse, Loki | Depuis les sous-réseaux applicatif et ops |
| Ops | Bastion, Grafana | Depuis les passerelles WireGuard |

Le point de terminaison de l'API EKS est privé. Les accès à S3, KMS, STS et ECR passent par des points de terminaison VPC. Les sorties vers Internet transitent par les passerelles NAT et sont restreintes par des politiques Cilium par nom de domaine.

## 9. Matrice des flux réseau

### 9.1 Flux autorisés

Tout flux absent de ce tableau est refusé par défaut (groupes de sécurité, politiques Cilium par identité, politiques Envoy).

| ID | Source | Destination | Protocole et port | Plan d'accès | Authentification | Motif |
| --- | --- | --- | --- | --- | --- | --- |
| F-01 | Terminal | Route 53 | DNS, UDP et TCP 53 | Public | Aucune (DNSSEC) | Résolution des noms publics |
| F-02 | Terminal | Global Accelerator, NLB, Envoy | TCP 443 (HTTP/1.1, HTTP/2, WebSocket), UDP 443 (HTTP/3) | Public | TLS 1.3 ; jeton DPoP au niveau applicatif | Toutes les routes `/v1/*` et le WebSocket |
| F-03 | Terminal | S3, point de terminaison régional | TCP 443 | Public | URL pré-signée (300 s) | Téléversement et téléchargement des pièces jointes chiffrées |
| F-04 | Envoy edge | OPA (même pod) | gRPC 9191, boucle locale | Public | Boucle locale du pod | Décision d'autorisation |
| F-05 | Envoy edge | Keycloak | TCP 8443 | Public | mTLS SPIFFE | Chemins du royaume `public` uniquement |
| F-06 | Envoy edge | Services REST | TCP 8443 | Public | mTLS SPIFFE | Routage des requêtes `/v1/*` |
| F-07 | Envoy edge | Centrifugo | TCP 8443 | Public | mTLS SPIFFE ; jeton de connexion Centrifugo | Connexions WebSocket |
| F-08 | Services | `conversation-api` | TCP 8443 | Interne | mTLS SPIFFE | Contrôle d'appartenance |
| F-09 | Services et consommateurs | Kafka | TCP 9093 | Interne | TLS natif, SVID SPIFFE | Production et consommation des topics `msg` et `read_pointers` |
| F-10 | Services | Routeur PostgreSQL, puis PostgreSQL | TCP 5432 | Interne | TLS natif, SVID SPIFFE | Accès au schéma du contexte uniquement |
| F-11 | Routeur PostgreSQL | API REST Patroni | TCP 8008 | Interne | mTLS SPIFFE | Détection du primaire |
| F-12 | Patroni | etcd | TCP 2379 | Interne | mTLS | Verrou de leader |
| F-13 | PostgreSQL | PostgreSQL | TCP 5432 | Interne | TLS, certificat de réplication | Réplication synchrone intra-région |
| F-14 | Services, Centrifugo, Envoy edge | ElastiCache | TCP 6379 | Interne | TLS, liste de contrôle d'accès | Cache, idempotence, limitation de débit, moteur Centrifugo |
| F-15 | `fanout-worker` | Centrifugo | gRPC 10000 | Interne | mTLS SPIFFE | Publication sur les canaux |
| F-16 | Services | S3, KMS, STS, ECR | TCP 443 via points de terminaison VPC | Interne | IAM (identité de pod EKS) | Contrôle des objets, chiffrement, images |
| F-17 | `push-worker` | Web Push, APNs, FCM | TCP 443 via NAT | Sortant | TLS, jetons des fournisseurs | Notifications de réveil ; noms de domaine en liste blanche |
| F-18 | cert-manager | Autorité ACME | TCP 443 via NAT | Sortant | TLS | Renouvellement des certificats publics |
| F-19 | Kafka (MirrorMaker 2) | Kafka de la région de reprise | TCP 9093 via interconnexion inter-régions | Interne | TLS, SVID SPIFFE | Réplication pour le RPO ≤ 1 s |
| F-20 | PostgreSQL | PostgreSQL de la région de reprise | TCP 5432 via interconnexion inter-régions | Interne | TLS, certificat de réplication | Réplica asynchrone inter-régions |
| F-21 | Agents OpenTelemetry | Passerelle OpenTelemetry | gRPC 4317 | Interne | mTLS SPIFFE | Traces, métriques, journaux |
| F-22 | Passerelle OpenTelemetry | ClickHouse, Loki | TCP 9440, TCP 3100 | Interne | mTLS SPIFFE | Stockage de la télémétrie |
| F-23 | Falco | Falcosidekick, puis Falco Talon | TCP 2801, TCP 2803 | Interne | mTLS SPIFFE | Chaîne de détection et de réponse |
| F-24 | Falco Talon | API EKS | TCP 443 | Interne | Compte de service à droits restreints (étiquetage de pods) | Quarantaine |
| F-25 | Chaîne d'audit | S3 Object Lock, compte de journalisation | TCP 443 via point de terminaison VPC | Interne | IAM, ajout seul | Scellement du journal d'audit |
| F-26 | Poste d'administration | Envoy edge, nom d'hôte du portail d'enrôlement | TCP 443 | Privé | mTLS par certificat de terminal, puis MFA WebAuthn | Obtention d'une clé WireGuard éphémère |
| F-27 | Poste d'administration | Passerelle WireGuard | UDP 51820 | Privé | Clé de pair WireGuard éphémère (8 h) | Seule entrée réseau du plan Privé |
| F-28 | Passerelle WireGuard | Bastion, à travers Suricata | TCP 22 | Privé | Certificat SSH nominatif de courte durée | Rebond obligatoire |
| F-29 | Bastion | API EKS, Grafana, console Keycloak, API REST Patroni, outils Kafka, API d'administration Centrifugo | TCP 443, 3000, 8443, 8008, 9093, 8000 | Privé | Identité nominative de l'opérateur, session enregistrée | Administration et supervision |
| F-30 | Bastion | `admin-api` | TCP 8443 | Privé | Identité nominative de l'opérateur | Opérations de support |

### 9.2 Flux explicitement interdits

| ID | Flux interdit | Contrôle |
| --- | --- | --- |
| FX-01 | Internet vers tout port autre que TCP 443 et UDP 443 du NLB et UDP 51820 de WireGuard | Groupes de sécurité et listes de contrôle d'accès réseau ; balayage externe continu (NFR-SEC-05) |
| FX-02 | Internet vers l'API EKS | Point de terminaison public désactivé |
| FX-03 | Plan Public vers une console ou une API d'administration (console Keycloak, royaume `ops`, Grafana, Patroni, Centrifugo, Kafka, `admin-api`) | Absence de route dans Envoy ; politiques Cilium par identité |
| FX-04 | Services applicatifs vers Internet, hors F-17 et F-18 | Politiques Cilium par nom de domaine |
| FX-05 | Bastion vers Internet | Groupe de sécurité sans règle sortante vers Internet ; blocage Suricata |
| FX-06 | Toute charge de travail vers le Bastion ou la passerelle WireGuard | Groupes de sécurité et politiques Cilium |
| FX-07 | Un service vers le schéma de données d'un autre contexte | Rôles PostgreSQL par contexte ; politiques Cilium par identité SPIFFE |
| FX-08 | Terminal vers une publication Centrifugo | Publication client désactivée sur tous les espaces de noms (DEC-09) |
| FX-09 | Région de reprise vers la région primaire en écriture applicative | Interconnexion limitée aux flux de réplication F-19 et F-20 |

## 10. Index des décisions

| ID | Décision | Document |
| --- | --- | --- |
| DEC-01 | Un service déployable par responsabilité, données privées par contexte | [01 — Cadrage et NFR](01-cadrage-et-nfr.md) |
| DEC-02 | Région primaire à Paris, région de reprise à Francfort en pilot light | [01 — Cadrage et NFR](01-cadrage-et-nfr.md) |
| DEC-03 | Chaîne d'entrée Route 53, Global Accelerator, NLB, Cilium, Envoy, sans CDN | Ce document, §4 |
| DEC-04 | Terminaison TLS 1.3 et HTTP/3 dans Envoy, WebSocket sur TCP | Ce document, §4 |
| DEC-05 | Délestage gradué piloté par le lag Kafka | Ce document, §4 |
| DEC-06 | Autorisation en deux étages | Ce document, §5 |
| DEC-07 | mTLS par proxy adjacent Envoy alimenté par SPIRE, TLS natif pour les protocoles de données | Ce document, §5 |
| DEC-08 | WireGuard à clés éphémères et Bastion inspecté par Suricata | Ce document, §5 |
| DEC-09 | Centrifugo en réception seule, moteur Redis | Ce document, §6 |
| DEC-10 | Kafka et PostgreSQL auto-hébergés sur des nœuds EKS dédiés | Ce document, §6 |
| DEC-11 | Redis managé et non autoritatif | Ce document, §6 |
| DEC-12 | Sync Engine en Web Worker et stockage local chiffré | Ce document, §6 |
| DEC-13 | Réponse automatique par quarantaine réseau plutôt que par suppression du pod | Ce document, §7 |
| DEC-14 | Journal d'audit WORM séparé des journaux opérationnels | Ce document, §7 |
