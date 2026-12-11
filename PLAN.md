# PLAN — Réalisation et validation industrielle sur 12 semaines

```mermaid
gantt
    title Plan de réalisation, semaines S1 à S12
    dateFormat YYYY-MM-DD
    axisFormat S%V
    tickInterval 1week

    section Phase 1 Fondations
    L1.1 Socle AWS multi-AZ, EKS Graviton, IaC        :l11, 2027-01-04, 14d
    L1.2 Cilium en refus par défaut, chaîne edge      :l12, 2027-01-11, 14d
    L1.3 KMS, SPIFFE/SPIRE, clés de signature         :l13, 2027-01-11, 14d
    L1.4 Keycloak OAuth 2.1 + PKCE + DPoP, OPA        :l14, 2027-01-11, 14d
    L1.5 WireGuard, Bastion durci, Suricata           :l15, 2027-01-04, 21d
    L1.6 Socles de données et télémétrie minimale     :l16, 2027-01-11, 14d
    L1.7 Gel des contrats, bouchons, tests de contrat :l17, 2027-01-04, 21d
    L1.8 Audit de durcissement CIS et Lynis           :l18, 2027-01-18, 7d
    J-1 Fondations acceptées, contrats v1.0.0         :milestone, j1, 2027-01-25, 0d

    section Phase 2 Cœur de messagerie
    L2.1 Envoi log-first et persistance               :l21, 2027-01-25, 21d
    L2.2 Synchronisation et long-polling              :l22, 2027-01-25, 21d
    L2.3 Centrifugo, proxys et révocation             :l23, 2027-02-01, 14d
    L2.4 Conversations, terminaux, annuaire MLS       :l24, 2027-01-25, 14d
    L2.5 Client React/MobX, Sync Engine, IndexedDB    :l25, 2027-01-25, 21d
    L2.6 Limitation de débit à deux niveaux           :l26, 2027-02-01, 14d
    L2.7 Mesures de calibrage                         :l27, 2027-02-08, 7d
    J-2 Messagerie de bout en bout                    :milestone, j2, 2027-02-15, 0d

    section Phase 3 Fonctions étendues et observabilité
    L3.1 Groupes de 500 membres                       :l31, 2027-02-15, 14d
    L3.2 Pointeurs High-Water Mark agrégés            :l32, 2027-02-15, 14d
    L3.3 Pièces jointes par URL pré-signées           :l33, 2027-02-15, 21d
    L3.4 Stockage historique O-HIST                   :l34, 2027-02-15, 21d
    L3.5 OpenTelemetry, ClickHouse, Loki, SLO         :l35, 2027-02-15, 14d
    L3.6 Falco eBPF et quarantaine                    :l36, 2027-02-22, 14d
    L3.7 Journal d'audit WORM                         :l37, 2027-02-22, 14d
    L3.8 Pilot light de Francfort                     :l38, 2027-02-22, 14d
    J-3 Périmètre fonctionnel complet                 :milestone, j3, 2027-03-08, 0d

    section Phase 4 Validation industrielle
    L4.1 Campagne de charge k6                        :l41, 2027-03-08, 14d
    L4.2 Chaos engineering                            :l42, 2027-03-08, 21d
    L4.3 Exercice de reprise régionale, levier A2     :l43, 2027-03-15, 7d
    L4.4 Calibration FinOps Graviton et KEDA          :l44, 2027-03-15, 14d
    DEP-FIN-01 Confirmation du tarif de support       :crit, dfin, 2027-03-08, 21d
    J-4 Décision de mise en production                :milestone, j4, 2027-03-29, 0d
```

| Attribut | Valeur |
| --- | --- |
| Statut | Livré (prompt 6) |
| Référentiel | [CLAUDE.md](CLAUDE.md) |
| Documents liés | [README.md](README.md), [01 — Cadrage et NFR](docs/01-cadrage-et-nfr.md), [02 — Architectures couplées](docs/02-architectures-couplees.md), [03 — Données et flux](docs/03-donnees-et-flux.md), [04 — Sécurité, MITRE ATT&CK et FinOps](docs/04-securite-mitre-finops.md), [api/openapi.yaml](api/openapi.yaml), [api/asyncapi.yaml](api/asyncapi.yaml), ADR [001](adr/001-uuidv7-et-idempotence.md), [002](adr/002-centrifugo-vs-custom-ws.md), [003](adr/003-segregation-vpn-wireguard-bastion-suricata.md) |
| Identifiants introduits | `Lx.y` (lots), `J-x` (jalons), `DEP-xx` et `DEP-FIN-01` (dépendances), `R-xx` (risques) |

Ce plan organise la réalisation et la validation de l'architecture spécifiée dans `docs/` et `api/`. Il n'introduit aucune exigence : chaque critère d'acceptation renvoie à un identifiant existant (`NFR-xxx-xx`, `DEC-xx`, `FM-xx`, `PO-xx`) et en reprend le seuil. Les dates du diagramme forment un calendrier de référence, la semaine S1 commençant le lundi 4 janvier 2027 (semaine ISO 1) ; seules comptent les semaines relatives S1 à S12.

## 1. Principes de pilotage

- Contrats d'abord : les contrats [api/openapi.yaml](api/openapi.yaml) et [api/asyncapi.yaml](api/asyncapi.yaml) sont gelés en version 1.0.0 au jalon J-1. À partir de ce jalon, NFR-MAINT-01 s'applique : aucun changement incompatible sans nouvelle version majeure. Tout écart constaté en implémentation se corrige d'abord dans la spécification, par l'architecte principal.
- Critère d'acceptation : un lot n'est accepté que si chaque critère de sa phase est mesuré, au seuil de l'exigence citée, par la méthode de vérification de [01](docs/01-cadrage-et-nfr.md). Un critère non tenu bloque le jalon ; il ne peut être reporté que par une décision tracée de l'architecte principal, qui en évalue l'effet sur les phases suivantes.
- Environnements : préproduction dans un compte AWS distinct, de topologie identique à la production (3 AZ, `eu-west-3`) ; production construite par le même code (NFR-MAINT-03) et ouverte au trafic après J-4 seulement. Les campagnes de charge et de chaos de la phase 4 se déroulent sur l'environnement de production avant ouverture, seul à disposer de la capacité nominale.
- Arbitrage : en cas de tension entre un critère de résilience et un objectif de coût ou de délai, la résilience prévaut (§3.5 de [CLAUDE.md](CLAUDE.md)).

## 2. Modèle d'exécution hybride

### 2.1 Rôles

| Rôle | Responsabilité |
| --- | --- |
| Architecte principal | Propriétaire de la spécification et des contrats ; arbitre les écarts ; prononce les jalons |
| Ingénierie plateforme | Infrastructure AWS et Kubernetes, socles de données, reprise régionale, calibration des coûts |
| Ingénierie sécurité | Plan Privé, identité, chiffrement, détection et réponse, audits de durcissement |
| Développement backend | Microservices Node.js/TypeScript par bounded context |
| Développement frontend | Client React/MobX, Sync Engine, stockage local chiffré |
| Qualité et performance | Tests de contrat, campagnes de charge et de chaos, instruments de mesure |
| Agents Claude Code | Tâches bornées confiées par un porteur humain, réalisées en dehors de tout accès de production |

Chaque lot a un porteur humain, seul responsable de son acceptation.

### 2.2 Règles applicables aux agents

| Règle | Contenu |
| --- | --- |
| Entrée | Toute tâche confiée à un agent cite l'opération (`operationId`) ou le canal du contrat concerné, les exigences et les décisions qu'elle applique, et le critère d'acceptation qui la clôt. Une tâche sans contrat de référence n'est pas confiée à un agent. |
| Production | Code, tests et configuration générés depuis les contrats : validateurs de requêtes et de réponses, clients typés, serveurs bouchons, schémas d'événements, tests de contrat. Chaque agent travaille dans une branche isolée et livre par demande de fusion. |
| Revue humaine obligatoire | Cryptographie (intégration MLS, hiérarchie de clés WebCrypto, DPoP, signature des jetons), politiques IAM et de compartiments, politiques Cilium, règles Falco et Suricata, configuration Patroni, et tout code qui supprime des données (purge des pièces jointes, étapes 6 et 7 de l'archivage historique). |
| Interdits | Aucun accès au plan Privé ni à la production : NFR-SEC-06 réserve l'exploitation à des identités nominatives passant par WireGuard et le Bastion. Aucun secret de production. Aucune modification des contrats, de `CLAUDE.md` ni des documents de spécification. |
| Contrôles d'intégration | Validation des contrats (Redocly CLI, `@asyncapi/parser`), tests de contrat, tests unitaires et par propriétés, analyse statique de sécurité, analyse des dépendances, signature des images, contrôle des politiques d'infrastructure (aucun point de terminaison public hors NFR-SEC-05). Une demande de fusion qui échoue à l'un d'eux est refusée. |

## 3. Phase 1 — Fondations infrastructure, sécurité et réseau (S1 à S3)

### 3.1 Livrables

| Lot | Livrable | Références |
| --- | --- | --- |
| L1.1 | Organisation de comptes AWS, restriction aux régions de l'Union européenne ; VPC sur 3 AZ en `eu-west-3` ; EKS sur nœuds ARM64 Graviton, Karpenter, KEDA ; GitOps ; synchronisation des horloges | Décision actée n° 1, NFR-MAINT-03, NFR-PRIV-01, NFR-OBS-03 |
| L1.2 | Cilium (eBPF) avec politiques réseau en refus par défaut ; Route 53, Global Accelerator, NLB, Envoy avec WAF Coraza et règles CRS ; matrice des flux F-01 à F-41 et FX-01 à FX-11 ; préservation de l'adresse IP source jusqu'à Envoy | §4 et §9 de [02](docs/02-architectures-couplees.md), DEC-03, DEC-04, DEC-06 |
| L1.3 | Clés AWS KMS (HSM FIPS 140-3 niveau 3) et clés multirégionales ; SPIRE et mTLS SPIFFE entre services ; clés de signature des jetons et leur rotation | NFR-SEC-02, NFR-SEC-08, DEC-07, DEC-27 |
| L1.4 | Keycloak (royaumes `public` et `ops`), OAuth 2.1 avec PKCE, jetons liés par DPoP ; OPA en autorisation externe d'Envoy | NFR-SEC-03, décision actée n° 7 |
| L1.5 | Portail d'enrôlement, passerelles WireGuard dans deux AZ, Bastion durci, Suricata en coupure, enregistrement des sessions, révocation automatique (F-36, F-37) | §3.1 de [CLAUDE.md](CLAUDE.md), DEC-08, ADR-003, NFR-SEC-06, NFR-SEC-16 |
| L1.6 | Kafka (Strimzi, KRaft, 3 brokers), Patroni (`pg-messages` et `pg-core`) avec volumes dimensionnés selon A1 sur la fenêtre de 7 jours (1 150 Go par membre), ElastiCache, compartiments S3 (pièces jointes, stockage historique, ressources statiques) ; collecteur OpenTelemetry et métriques de base, nécessaires aux mesures des phases 2 et 3 | §6.3 de [02](docs/02-architectures-couplees.md), DEC-10, DEC-11, DEC-29 |
| L1.7 | Contrats gelés en version 1.0.0 ; serveurs bouchons et tests de contrat générés ; gabarit de service Node.js/TypeScript (instrumentation, validation, journalisation sans contenu) | NFR-MAINT-01, NFR-SEC-09, DEC-01 |
| L1.8 | Audit de durcissement : CIS Benchmark d'EKS et du système des nœuds, Lynis sur le Bastion et les passerelles WireGuard | Guides de l'ANSSI, §5 de [README.md](README.md) |

### 3.2 Dépendances

- Entrée : DEP-01 (quotas AWS) levée en S1.
- Internes : L1.2, L1.4 et L1.6 dépendent du socle L1.1 et des identités SPIFFE de L1.3 ; L1.8 s'exécute sur les composants livrés par L1.1 et L1.5.
- Sortie : la phase 2 ne démarre qu'au jalon J-1. Les services de la phase 2 s'appuient sur les contrats gelés (L1.7) et sur les socles de données (L1.6).

### 3.3 Découpage d'exécution

| Lot | Porteur | Tâches confiées aux agents | Entrée de référence | Sortie vérifiable |
| --- | --- | --- | --- | --- |
| L1.1 | Ingénierie plateforme | Modules d'infrastructure décrite par le code ; contrôles de dérive | §8 et §11 de [02](docs/02-architectures-couplees.md) | Plan d'infrastructure sans écart, dérive nulle |
| L1.2 | Ingénierie plateforme | Politiques Cilium dérivées de la matrice des flux ; tests positifs et négatifs de chaque flux | §9 de [02](docs/02-architectures-couplees.md) | Matrice de flux exécutable au vert |
| L1.3, L1.4 | Ingénierie sécurité | Tests de conformité OAuth 2.1, PKCE et DPoP ; scénario de rotation des clés | DEC-27, NFR-SEC-03 | Rapport de conformité, rotation rejouable |
| L1.5 | Ingénierie sécurité | Banc de mesure de la révocation (sondes toutes les 100 ms) | NFR-SEC-16, §3.8 de [04](docs/04-securite-mitre-finops.md) | Distribution des délais sur 100 exécutions |
| L1.6 | Ingénierie plateforme | Configuration déclarative des topics, des grappes et des compartiments | §3 de [03](docs/03-donnees-et-flux.md) | Paramètres conformes au tableau du §3.3 de [03](docs/03-donnees-et-flux.md) |
| L1.7 | Architecte principal | Génération des bouchons, des clients typés et des tests de contrat | [api/](api/openapi.yaml) | Contrats valides, bouchons publiés |
| L1.8 | Ingénierie sécurité | Exécution des outils d'audit et rapport d'écarts | Guides de l'ANSSI | Rapport signé, dérogations listées |

### 3.4 Critères d'acceptation (Definition of Done)

| Critère | Seuil | Exigence | Méthode |
| --- | --- | --- | --- |
| Exposition sur Internet | Seuls TCP 443, UDP 443 et UDP 51820 joignables | NFR-SEC-05, FX-01, FX-02 | Balayage externe de toutes les adresses publiques |
| Refus par défaut | 100 % des flux F-xx déployés acceptés ; 100 % des flux FX-xx applicables refusés ; 0 flux non déclaré accepté | §9 de [02](docs/02-architectures-couplees.md) | Matrice de flux exécutable, tests négatifs |
| TLS externe | TLS 1.3 exclusivement, sans 0-RTT | NFR-SEC-01 | Analyse TLS de chaque point d'entrée |
| mTLS intra-cluster | 100 % des flux en mTLS SPIFFE ; SVID ≤ 1 h | NFR-SEC-02 | Inventaire des connexions ; durée de vie des SVID |
| Authentification | PKCE S256 obligatoire ; jeton d'accès ≤ 5 min lié par DPoP ; rotation des jetons de rafraîchissement ; preuve DPoP rejouée refusée | NFR-SEC-03 | Tests de conformité automatisés |
| Clés de signature | Rotation complète (publication, activation, retrait) sans aucun refus de jeton valide ; cache JWKS ≤ 10 min | DEC-27 | Rotation rejouée en préproduction sous trafic synthétique |
| Chiffrement au repos | 100 % des volumes EBS et compartiments S3 chiffrés par KMS | NFR-SEC-08 | Règles de configuration AWS Config |
| Accès d'exploitation | 100 % des accès par WireGuard (certificat et MFA) puis Bastion ; 100 % des sessions enregistrées | NFR-SEC-06 | Tentative de contournement ; revue des enregistrements |
| Révocation d'un accès d'exploitation | ≤ 5 s au p99, 99e valeur ordonnée sur 100 exécutions | NFR-SEC-16 | Signature Suricata de test, sondes toutes les 100 ms |
| Perte du VPN ou du Bastion | Seconde passerelle active ; Bastion reconstruit en ≤ 15 min | FM-13, S-09 | Arrêt provoqué d'une passerelle et du Bastion |
| Infrastructure décrite par le code | 100 % des ressources créées depuis le dépôt ; 0 modification manuelle | NFR-MAINT-03 | Détection de dérive |
| Localisation des données | 100 % des ressources en région de l'Union européenne | NFR-PRIV-01 | Politique de restriction des régions ; inventaire |
| Horloges | Écart ≤ 1 ms sur tous les nœuds | NFR-OBS-03 | Métrique d'écart chrony |
| Durcissement | CIS : 100 % des contrôles de niveau 1 conformes ou couverts par une dérogation signée du RSSI ; Lynis : 0 avertissement | Guides de l'ANSSI | Rapports d'audit archivés |
| Adresse IP source | Adresse du terminal visible par Envoy pour les filtres 1 et 3 de la chaîne edge | §4 de [02](docs/02-architectures-couplees.md) | Test de bout en bout depuis l'extérieur |
| Contrats | 0 erreur Redocly CLI et `@asyncapi/parser` ; bouchons publiés pour 100 % des opérations | NFR-MAINT-01 | Chaîne d'intégration |

## 4. Phase 2 — Cœur de messagerie modulaire et client web offline-first (S4 à S6)

### 4.1 Livrables

| Lot | Livrable | Références |
| --- | --- | --- |
| L2.1 | `messaging-api` (`POST /v1/messages`, en-tête `Idempotency-Key`) et `messaging-writer` : production dans le topic `msg` avec `acks=all`, facteur de réplication 3 et `min.insync.replicas=2` ; persistance par lots dans `messaging.message`, partitionnée par jour de `msg_id` UUIDv7 ; filigrane de stabilité ; déduplication à trois niveaux | Décisions actées n° 3 et 4, DEC-16 à DEC-18, ADR-001 |
| L2.2 | `sync-api` : `GET /v1/sync` (`since_msg_id`, `limit` ≤ 100, `wait_seconds` de 0 à 30), vue `messaging.sync_feed` sur les réplicas, réveil du long-polling par le topic `msg`, autorisation par objet ; `POST /v1/delivery-acks` et `PUT /v1/conversations/{conversation_id}/read-pointer` dans leur forme de base | DEC-22, §3.4 de [03](docs/03-donnees-et-flux.md), décision actée n° 2 |
| L2.3 | Centrifugo en réception seule : `POST /v1/realtime/tokens`, proxys de connexion et de rafraîchissement dans `sync-api`, souscriptions côté serveur aux canaux `personal:#{user_id}` et `conversation:{conversation_id}`, souscription et publication côté client désactivées, file persistante des appels d'API serveur, `fanout-worker` | DEC-09, DEC-23, ADR-002, FX-08, FX-10 |
| L2.4 | `conversation-api`, `device-registry` (enregistrement, révocation, versions de jetons), `mls-directory` | DEC-01, BC-01, BC-02, BC-05 |
| L2.5 | Client React/MobX ; Sync Engine en Web Worker (outbox, reprise, repli en long-polling, fusion par `msg_id`) ; IndexedDB chiffré par la WebCrypto API avec clés non extractibles ; bibliothèque MLS compilée en WebAssembly | DEC-12, DEC-20, §5.2 de [03](docs/03-donnees-et-flux.md) |
| L2.6 | Limitation de débit : deux filtres Envoy en série (terminal, puis utilisateur), compteurs partagés dans ElastiCache, comportement par classe en cas d'indisponibilité, en-têtes `RateLimit-*` et `Retry-After` | DEC-24, §2.2 de [01](docs/01-cadrage-et-nfr.md) |
| L2.7 | Mesures de calibrage : débit par partition et par consommateur, volume de WAL, transmission du jeton dans les données de la commande de connexion par le SDK, durée moyenne des connexions sur le banc | DEC-19, DEC-23, §5.3 de [04](docs/04-securite-mitre-finops.md) |

### 4.2 Dépendances

- Entrée : jalon J-1 ; DEP-02 (bibliothèque MLS et sa revue de sécurité) et DEP-05 (terminal de référence) levées en S4.
- Internes : L2.3 dépend de L2.4 (statut des terminaux, appartenances) ; L2.5 dépend des bouchons de L1.7 jusqu'à la disponibilité de L2.1 à L2.3, puis des services réels ; L2.7 dépend de L2.1 et L2.3.
- Sortie : les fonctions de la phase 3 (groupes, pièces jointes, stockage historique) s'appuient sur L2.1, L2.2 et L2.4.

### 4.3 Découpage d'exécution

| Lot | Porteur | Tâches confiées aux agents | Entrée de référence | Sortie vérifiable |
| --- | --- | --- | --- | --- |
| L2.1 | Développement backend | Validateurs et gestionnaires de `sendMessage` ; producteur et consommateur Kafka ; tests par propriétés de la déduplication et du filigrane | `POST /v1/messages`, canal `msg` | Tests de contrat et de propriétés au vert |
| L2.2 | Développement backend | Construction des pages, filtrage par périmètre, tests d'autorisation par injection d'objets hors périmètre | `GET /v1/sync`, §3.4 de [03](docs/03-donnees-et-flux.md) | 0 objet hors périmètre servi |
| L2.3 | Développement backend | Points d'entrée gRPC des proxys, file persistante, tests de révocation | DEC-23, `createRealtimeConnectionToken`, `centrifugoConnectionToken` | Mesures de NFR-SEC-15 |
| L2.4 | Développement backend | Services de gestion, versions de jetons, événements d'appartenance | BC-01, BC-02, BC-05 | Tests de contrat au vert |
| L2.5 | Développement frontend | Machine d'états de l'outbox, fusion, banc de performance client | §5.2 de [03](docs/03-donnees-et-flux.md), DEC-20 | Mesures de NFR-PERF-06 et NFR-PERF-07 |
| L2.6 | Ingénierie plateforme | Descripteurs de limitation, tests de concurrence sur une clé | `x-rate-limit` des opérations | Mesures de NFR-SEC-13 et NFR-SEC-17 |
| L2.7 | Qualité et performance | Scénarios de mesure et exploitation des résultats | DEC-19 | Valeurs reportées dans la spécification |

### 4.4 Critères d'acceptation (Definition of Done)

| Critère | Seuil | Exigence | Méthode |
| --- | --- | --- | --- |
| Conformité aux contrats | 100 % des opérations et messages couverts par des tests de contrat au vert ; couverture de l'OWASP API Security Top 10 (2023) | NFR-MAINT-01, NFR-SEC-09 | Tests de contrat générés ; revue OWASP par opération |
| Acquittement log-first | 0 message acquitté perdu lors de l'arrêt d'un broker pendant l'envoi | Décision actée n° 3, FM-06 | Journal d'acquittements de l'injecteur comparé au topic |
| Idempotence | Même `Idempotency-Key` rejouée par un même terminal : même `msg_id` pendant 24 h ; 0 doublon dans la synchronisation | NFR-RES-02, DEC-18 | Rejeu automatisé, comparaison des `msg_id` |
| Ordre et complétude | 0 message apparu sous le curseur d'un terminal ; ordre des `msg_id` respecté | NFR-RES-03, DEC-16 | Test par propriétés à écrivains concurrents |
| Permutation PostgreSQL planifiée | 0 transaction validée perdue | NFR-RES-08 (préalable) | Permutation Patroni sous charge réduite |
| Révocation temps réel | ≤ 1 s au p99 et ≤ 300 s dans tous les cas ; 0 connexion ouverte avec un jeton antérieur à la révocation ; 0 jeton rejoué accepté ; 0 souscription côté client acceptée | NFR-SEC-15, FX-10 | Tests automatisés de révocation et de souscription |
| Repli en long-polling | ≤ 10 s après l'échec du WebSocket | NFR-RES-07, FM-04, FM-14 | WebSocket bloqué par un proxy ; proxys de `sync-api` arrêtés |
| Limitation de débit | Requêtes acceptées ≤ limite + nombre de pods Envoy sur une même clé ; en-têtes présents sur 100 % des réponses ; comportement conforme à la classe lors d'une coupure d'ElastiCache ; reprise du terminal conforme | NFR-SEC-11, NFR-SEC-13, NFR-SEC-14, NFR-SEC-17 | Tests de concurrence, tests de contrat, coupure provoquée |
| Confidentialité | 0 contenu en clair stocké ou journalisé | NFR-SEC-04 | Analyse automatique des journaux et des tables |
| Client | Traitement d'une trame p95 < 50 ms ; affichage hors ligne p75 < 1 s sur le terminal de référence ; deux dernières versions des navigateurs cibles | NFR-PERF-06, NFR-PERF-07, NFR-COMP-01 | Banc de performance client ; matrice de navigateurs |
| Stockage local | Clés WebCrypto non extractibles ; enregistrements chiffrés en AES-256-GCM | NFR-SEC-08, DEC-20 | Inspection d'IndexedDB ; tests d'extraction |
| Propagation des traces | 100 % des requêtes et des enregistrements Kafka avec `traceparent` | NFR-OBS-01 | Tests de contrat ; échantillons |
| Déploiement | Déploiements progressifs ; chaque unité livrée indépendamment | NFR-DISP-04, NFR-MAINT-02 | Revue de la chaîne de déploiement |
| Calibrage des partitions | Débit mesuré ≥ 157 msg/s par partition et par consommateur (7 500 msg/s de H-06 / 48 partitions = 156,25) ; à défaut, réexamen de DEC-19 | DEC-19 | Banc de consommation |
| Mesures FinOps | Volume de WAL et durée des connexions mesurés, reportés dans le modèle | §5.13 de [04](docs/04-securite-mitre-finops.md) | Recalage du modèle |

## 5. Phase 3 — Fonctionnalités étendues et observabilité (S7 à S9)

### 5.1 Livrables

| Lot | Livrable | Références |
| --- | --- | --- |
| L3.1 | Groupes jusqu'à 500 membres : messages de gestion MLS jusqu'à 1 Mio (Welcome d'un groupe de 500 membres), sérialisation des Commits par époque, diffusion vers 750 terminaux | Décision actée n° 6, §3.3 de [03](docs/03-donnees-et-flux.md), H-15 |
| L3.2 | Pointeurs High-Water Mark : remise par terminal, lecture par utilisateur, agrégation par utilisateur pour les autres membres, règles de présence de `device_id`, topic `read_pointers`, `StatusUpdate` | Décision actée n° 8, §3.4 de [03](docs/03-donnees-et-flux.md) |
| L3.3 | Pièces jointes : `POST /v1/attachments/presigned-url`, `GET /v1/attachments/{attachment_id}/download-url`, chiffrement sur le terminal, durabilité couplée au message, purge des orphelins | Décision actée n° 9, DEC-21, NFR-SEC-10, NFR-RES-09 |
| L3.4 | Stockage historique : `history-archiver` et son protocole d'intégrité en 7 étapes, lecture historique dans `sync-api`, frontière `messaging.history_boundary`, cycle de vie à 31 jours, test d'équivalence entre les deux sources | DEC-29, §3.5 de [03](docs/03-donnees-et-flux.md), NFR-RES-11, NFR-PERF-09 |
| L3.5 | Observabilité complète : OpenTelemetry, ClickHouse, Loki, Grafana ; SLI et SLO ; alertes par taux de combustion du budget d'erreur | §7.1 de [02](docs/02-architectures-couplees.md), §5 de [01](docs/01-cadrage-et-nfr.md) |
| L3.6 | Watchdog Falco eBPF, Falcosidekick et Falco Talon : quarantaine réseau automatique | DEC-13, NFR-SEC-07 |
| L3.7 | Journal d'audit sur S3 Object Lock en mode conformité, 365 jours, compte de journalisation séparé ; événements d'archivage historique inclus | DEC-14, NFR-OBS-04, PO-04 |
| L3.8 | Pilot light de Francfort : VPC, plan de contrôle EKS, MirrorMaker 2, réplica PostgreSQL inter-régions, réplication des compartiments (dont le stockage historique), contrôles de préparation | DEC-02, §11 de [02](docs/02-architectures-couplees.md), NFR-RES-10 |

### 5.2 Dépendances

- Entrée : jalon J-2.
- Internes : L3.4 dépend de L2.1 et L2.2 et de la réplication de L3.8 pour l'étape 5 de son protocole ; L3.7 doit précéder la mise en service de L3.4, dont chaque archivage est scellé dans le journal d'audit ; L3.6 et L3.7 s'appuient sur L3.5.
- Externe : DEP-06 (confirmation de la durée de conservation du journal d'audit par le DPO, PO-04) avant l'activation du mode conformité en production, la durée d'un objet verrouillé en mode conformité ne pouvant plus être réduite.
- Sortie : la phase 4 exige le périmètre fonctionnel complet, la télémétrie de L3.5 pour les mesures et le pilot light de L3.8 pour l'exercice régional.

### 5.3 Découpage d'exécution

| Lot | Porteur | Tâches confiées aux agents | Entrée de référence | Sortie vérifiable |
| --- | --- | --- | --- | --- |
| L3.1 | Développement backend et frontend | Sérialisation des Commits, gestion des réponses 409 côté client | §3.3 de [03](docs/03-donnees-et-flux.md) | Tests de concurrence sur une époque |
| L3.2 | Développement backend | Construction des pointeurs par liste de champs autorisés ; tests de contrat sur les quatre contextes | Schémas `DeliveryAck` et `ReadPointer` | 0 `device_id` divulgué, 0 valeur `null` |
| L3.3 | Développement backend et frontend | Opérations de pièces jointes, purge horaire, file de téléversement du client | Opérations de pièces jointes, §5.3 de [03](docs/03-donnees-et-flux.md) | Mesures de NFR-SEC-10 et NFR-RES-09 |
| L3.4 | Développement backend ; revue humaine des étapes 6 et 7 | Export, vérification indépendante, lecture historique, test d'équivalence, injection de fautes | §3.5 de [03](docs/03-donnees-et-flux.md) | Journal d'archivage, rapport d'équivalence |
| L3.5 | Ingénierie plateforme | Tableaux de bord des SLI, règles d'alerte, configuration d'échantillonnage | §5 de [01](docs/01-cadrage-et-nfr.md) | Alertes déclenchées sur incident simulé |
| L3.6 | Ingénierie sécurité ; revue humaine des règles | Scénarios d'intrusion simulée par technique MITRE ATT&CK | §3 de [04](docs/04-securite-mitre-finops.md) | Délais de quarantaine mesurés |
| L3.7 | Ingénierie sécurité | Chaîne de scellement, test de suppression refusée | DEC-14 | Preuve de refus de suppression |
| L3.8 | Ingénierie plateforme | Superposition GitOps de reprise, contrôles de préparation | §11 de [02](docs/02-architectures-couplees.md) | Contrôles NFR-RES-10 au vert |

### 5.4 Critères d'acceptation (Definition of Done)

| Critère | Seuil | Exigence | Méthode |
| --- | --- | --- | --- |
| Groupes | Welcome d'un groupe de 500 membres accepté (≤ 1 Mio avant encodage) ; un seul Commit accepté par époque, le second refusé en 409 | Décision actée n° 6, §3.3 de [03](docs/03-donnees-et-flux.md) | Tests de concurrence |
| Pointeurs | 0 régression d'un pointeur ; aucun statut par message stocké ; 0 `device_id` d'un autre membre servi ; 0 champ à `null` | Décision actée n° 8, §3.4 de [03](docs/03-donnees-et-flux.md) | Tests de contrat sur les quatre contextes |
| Pièces jointes | ≤ 100 Mio ; URL valides 300 s ; orphelins purgés après 24 h ; 0 message acquitté référençant un objet absent ou incomplet | NFR-SEC-10, NFR-RES-09 | Tests d'API ; contrôle quotidien de cohérence |
| Intégrité de l'archivage | 0 partition supprimée sans réussite des étapes 1 à 5 ; chacune des trois fautes injectées (objet altéré, réplication incomplète, échantillon divergent) bloque la suppression | NFR-RES-11, FM-16 | Injection de fautes en préproduction |
| Équivalence des sources | 0 écart entre la synchronisation d'un même curseur servie par PostgreSQL avant archivage et par le stockage historique après archivage, sur 30 jours de données synthétiques | NFR-RES-11 | Test d'équivalence automatisé |
| Préservation des contrats | 0 modification des schémas, paramètres et codes de réponse de `GET /v1/sync` | NFR-MAINT-01, DEC-29 | Comparaison des contrats ; tests de contrat sur les deux sources |
| Latence historique, mesure préalable | p99 < 500 ms par page sur le banc, profil extrême de 1 000 conversations compris | NFR-PERF-09 | Banc ciblé ; mesure définitive en phase 4 |
| Expiration | 0 objet historique de plus de 31 jours ; 0 droit de suppression accordé à une identité | NFR-PRIV-02, FX-11 | Contrôle quotidien ; analyse des politiques IAM |
| Indisponibilité du stockage historique | `503` avec `Retry-After` sur les seuls curseurs anciens ; 0 erreur sur les curseurs récents | FM-15 | Coupure simulée de l'accès S3 de `sync-api` |
| Traces | 100 % des traces en erreur ou de plus de 200 ms conservées, 1 % des autres ; 210 traces/s au pic | NFR-OBS-02 | Volumétrie ClickHouse sous charge synthétique |
| SLO et alertes | SLI publiés ; alertes de taux de combustion conformes au §5.3 de [01](docs/01-cadrage-et-nfr.md) | NFR-DISP-01 | Incident simulé, déclenchement vérifié |
| Quarantaine | < 2 s entre la détection Falco et l'application de la quarantaine | NFR-SEC-07 | Intrusions simulées (T1059, T1567 et T1485 notamment) |
| Journal d'audit | Mode conformité 365 jours ; suppression refusée | NFR-OBS-04 | Test de suppression |
| WAF | Règles CRS à la dernière version publiée ; patch virtuel appliqué en ≤ 24 h lors de l'exercice | NFR-SEC-12 | Exercice de patch virtuel |
| Préparation de la reprise | Retard de MirrorMaker 2 < 500 ms ; retard du réplica PostgreSQL < 1 s ; 100 % des images présentes à Francfort | NFR-RES-10 | Contrôles automatiques quotidiens |
| Accessibilité | WCAG 2.2 niveau AA | NFR-UX-01 | Audit selon le RGAA |

## 6. Phase 4 — Validation industrielle (S10 à S12)

### 6.1 Livrables

| Lot | Livrable | Références |
| --- | --- | --- |
| L4.1 | Campagne de charge k6 depuis une infrastructure d'injection extérieure au compte de production : 150 000 connexions WebSocket simultanées, 5 000 msg/s pendant 1 h, tempête de reconnexions, limitation de débit à 21 000 puis 31 500 req/s, repli massif en long-polling, groupes de 500 membres, synchronisations à curseur ancien, validation d'A1 sur volumes remplis à 75 % | §4 de [01](docs/01-cadrage-et-nfr.md), §5.6 de [04](docs/04-securite-mitre-finops.md) |
| L4.2 | Campagne de chaos engineering : coupure de Redis, bascule du primaire PostgreSQL sous Patroni avec vérification stricte du RPO nul, perte d'une AZ, arrêts de pods, perte de brokers, indisponibilité du stockage historique, échec d'archivage ; essai d'endurance de 72 h | §6.3.2 de [02](docs/02-architectures-couplees.md), §6 de [03](docs/03-donnees-et-flux.md), PO-05 |
| L4.3 | Exercice de reprise régionale sur le pilot light réduit, condition suspensive du levier A2 | §11.7 de [02](docs/02-architectures-couplees.md), §5.6 de [04](docs/04-securite-mitre-finops.md) |
| L4.4 | Calibration FinOps : planchers et incréments KEDA mesurés, consommation Graviton, facteur d'index d'O-IDX, disponibilité du stockage hiérarchisé de Kafka (O-KTS), recalage du modèle, décision sur O-SP3 | §5 de [04](docs/04-securite-mitre-finops.md), PO-09 |
| DEP-FIN-01 | Confirmation du tarif du support AWS Business et recalcul du coût complet de S2 et de S2 sans A2 | §5.10 de [04](docs/04-securite-mitre-finops.md), NFR-COST-02, PO-09 |

### 6.2 Dépendances

- Entrée : jalon J-3 ; DEP-04 (infrastructure d'injection) levée en S9.
- Internes : L4.3 suit les campagnes de charge, qui fournissent le profil de charge nominale rejoué à Francfort ; L4.4 exploite les mesures de L4.1 à L4.3 ; la décision sur A2 précède le recalcul final du coût complet.
- Externes : DEP-03 (stockage hiérarchisé de Kafka en disponibilité générale) avant la décision sur O-KTS ; DEP-FIN-01 avant la validation du budget de production, donc avant J-4.

### 6.3 Découpage d'exécution

| Lot | Porteur | Tâches confiées aux agents | Entrée de référence | Sortie vérifiable |
| --- | --- | --- | --- | --- |
| L4.1 | Qualité et performance | Scripts k6 dérivés des contrats et des profils du tableau 2.1 de [01](docs/01-cadrage-et-nfr.md) ; dépouillement des histogrammes | NFR-PERF-01 à 09, NFR-SCAL-01 à 03 | Rapport de charge par exigence |
| L4.2 | Ingénierie plateforme ; exécution humaine sur la production avant ouverture | Scénarios de fautes automatisés ; vérificateur du RPO | §6 de [03](docs/03-donnees-et-flux.md) | Rapport par mode de défaillance, cotations FMEA mises à jour |
| L4.3 | Ingénierie plateforme ; exécution humaine | Contrôles automatiques de l'exercice ; chronométrage des étapes | §11.6 et §11.7 de [02](docs/02-architectures-couplees.md) | RTO et RPO mesurés, décision sur A2 |
| L4.4 | Architecte principal et ingénierie plateforme | Recalage du modèle sur les mesures ; projection au MAU | §5 de [04](docs/04-securite-mitre-finops.md) | Modèle recalé, coût complet projeté |

Le vérificateur du RPO tient le journal de tous les `msg_id` acquittés par l'injecteur. Après chaque bascule, il contrôle que 100 % de ces messages sont présents dans le topic `msg` et, une fois la persistance rattrapée, dans `messaging.message` ; il compare en outre la dernière transaction validée de l'ancien primaire à l'historique du nouveau.

### 6.4 Critères d'acceptation (Definition of Done)

| Critère | Seuil | Exigence | Méthode |
| --- | --- | --- | --- |
| Connexions simultanées | 150 000, maintenues après reconnexion sur 2 AZ lors de la perte d'une AZ | NFR-SCAL-01 | k6 ; arrêt d'une AZ en cours de palier |
| Débit et latence de bout en bout | 5 000 msg/s pendant 1 h, p99 de bout en bout < 200 ms, y compris après perte d'une AZ | NFR-PERF-04, NFR-PERF-01 | k6 avec horloge partagée et corrélation par `traceparent` |
| Latences par segment | Acquittement p99 < 150 ms ; traitement serveur de l'envoi p99 < 50 ms ; synchronisation récente p99 < 100 ms ; synchronisation historique p99 < 500 ms par page | NFR-PERF-02, NFR-PERF-03, NFR-PERF-05, NFR-PERF-09 | Histogrammes Envoy et `sync-api` étiquetés par source |
| Limitation de débit sous charge | À 21 000 puis 31 500 req/s : surcoût p99 ≤ 2 ms ; débit admis identique ; 0 erreur ; processeur ≤ 60 % pour le service, ≤ 50 % pour ElastiCache ; jamais premier composant saturé | NFR-PERF-08 | Test comparatif avec et sans limitation |
| Tempête de reconnexions | 150 000 reconnexions en ≤ 30 s à ≤ 5 000 connexions/s ; 50 000 en ≤ 10 s après perte d'une AZ | NFR-RES-05 | k6, métriques Envoy et Centrifugo |
| Repli massif en long-polling | Charge edge jusqu'à 44 000 req/s absorbée sans saturation | FM-04 | Arrêt de Centrifugo sous charge nominale |
| Groupes de 500 membres | p99 de bout en bout < 200 ms pour une diffusion vers 750 terminaux | NFR-SCAL-02 | k6 sur groupe de taille maximale |
| Élasticité et délestage | KEDA déclenché à 5 000 messages de lag, pods prêts en < 30 s ; N1, N2 et N3 à 10 000, 50 000 et 200 000 messages de lag | NFR-SCAL-03, NFR-RES-06 | Injection de charge en créneau et de lag |
| Occupation de `pg-messages` (A1) | Les six critères de validation d'A1 tenus sur volumes remplis à 75 % ; alertes à 70, 75 et 80 % déclenchées | §5.6 de [04](docs/04-securite-mitre-finops.md) | Palier de charge à 75 % d'occupation |
| Coupure de Redis | Modes dégradés de FM-01 et FM-02 ; 0 message perdu ; comportement par classe de la limitation | FM-01, FM-02, NFR-SEC-17 | Bascule puis coupure d'ElastiCache sous charge |
| Bascule du primaire PostgreSQL | < 10 s jusqu'à la première écriture de `messaging-writer`, 99e valeur ordonnée sur 100 exécutions par scénario ; RPO = 0 : 100 % des messages acquittés retrouvés, 0 transaction validée perdue ; 0 double primaire ; 0 promotion intempestive en 72 h d'endurance sous gigue ; 0 erreur 5xx sur l'envoi | NFR-RES-08, NFR-DISP-03, S-03, PO-05 | Protocole du §6.3.2 de [02](docs/02-architectures-couplees.md), vérificateur du RPO |
| Perte d'une zone de disponibilité | RPO 0 ; RTO ≤ 60 s | S-07, NFR-RES-01 | Isolement réseau d'une AZ sous charge nominale |
| Arrêts de pods et de brokers | 0 perte de donnée ; élection et reprise en < 10 s | NFR-SCAL-04, FM-06, FM-07 | Arrêts aléatoires sous charge |
| Stockage historique | Comportements de FM-15 et FM-16 vérifiés sous charge | FM-15, FM-16 | Coupure de l'accès S3, archivage en échec |
| Reprise régionale | RTO ≤ 30 min ; RPO ≤ 1 s ; 5 000 msg/s et 150 000 connexions absorbés pendant 1 h avec NFR-PERF-01 tenue ; tous les critères du §11.7 de [02](docs/02-architectures-couplees.md) tenus pour adopter A2, sinon retour au dimensionnement de S0 | NFR-RES-01, S-08, A2 | Exercice selon la procédure du §11.6 de [02](docs/02-architectures-couplees.md) |
| FMEA | Cotations réévaluées ; aucun mode à 100 ou plus | §6 de [03](docs/03-donnees-et-flux.md) | Revue après les campagnes |
| Coût d'infrastructure | Coût projeté au MAU < 0,015 € par mois sur le modèle recalé | NFR-COST-01 | Modèle de [04](docs/04-securite-mitre-finops.md) recalé sur les mesures |
| Coût complet | < 15 000 € par mois support inclus, soit < 0,015 € / MAU / mois, sur le tarif confirmé (DEP-FIN-01) | NFR-COST-02, PO-09 | Recalcul de S2 et de S2 sans A2 |
| Engagements | Planchers mesurés ; décision sur O-SP3 tracée ; utilisation prévisionnelle des engagements ≥ 95 % | DEC-28, §5.13 de [04](docs/04-securite-mitre-finops.md) | Analyse des planchers mesurés |

## 7. Dépendances externes et financières

| ID | Nature | Objet | Requise pour | Échéance | Effet si non levée |
| --- | --- | --- | --- | --- | --- |
| DEP-01 | Fournisseur | Quotas AWS (instances Graviton, EKS, Global Accelerator, adresses IP) en `eu-west-3` et `eu-central-1` | L1.1, L3.8, L4.1 | S1 | Report de la phase 1 |
| DEP-02 | Technique | Bibliothèque MLS compilée en WebAssembly et sa revue de sécurité | L2.5, L3.1 | S4 | Client sans chiffrement de bout en bout : J-2 non prononcé |
| DEP-03 | Technique | Version de Kafka où le stockage hiérarchisé est en disponibilité générale, avec un greffon de stockage distant libre | Décision sur O-KTS (L4.4) | S12 | O-KTS non appliqué : +188 € d'infrastructure, coût complet de S2 à 15 004 € |
| DEP-04 | Moyens de test | Infrastructure d'injection k6 distribuée, capable de 150 000 connexions WebSocket et de 44 000 req/s, hors du compte de production ; son coût n'entre pas dans NFR-COST-01 | L4.1 | S9 | Phase 4 non exécutable |
| DEP-05 | Moyens de test | Terminal de référence (mobile milieu de gamme) et matrice de navigateurs | L2.5 | S4 | NFR-PERF-06, NFR-PERF-07 et NFR-COMP-01 non mesurables |
| DEP-06 | Juridique | Confirmation par le DPO de la durée de conservation du journal d'audit | L3.7 en production | S9 | Mode conformité non activé en production ; J-4 non prononcé |
| DEP-FIN-01 | Financière | Confirmation du tarif du support AWS Business au moment de la souscription, puis recalcul du coût complet mensuel de S2 et de S2 sans A2 sur ce tarif | Validation du budget de production | Avant J-4 | Budget de production non validé : J-4 non prononcé |

DEP-FIN-01 est la seule dépendance financière. Le coût du support est aujourd'hui estimé sur la grille publique du palier Business (§5.10 de [04](docs/04-securite-mitre-finops.md)). Le plafond de 15 000 € par mois s'entend support inclus. Sur cette estimation, S2 s'établit à 14 803 € et S2 sans A2 à 15 204 € (PO-09).

## 8. Jalons

| Jalon | Fin de semaine | Conditions de passage |
| --- | --- | --- |
| J-1 | S3 | Critères du §3.4 tenus ; contrats gelés en version 1.0.0 |
| J-2 | S6 | Critères du §4.4 tenus ; envoi, synchronisation et réception temps réel de bout en bout sur le client web |
| J-3 | S9 | Critères du §5.4 tenus ; stockage historique validé en préproduction ; pilot light opérationnel |
| J-4 | S12 | Critères du §6.4 tenus ; décision sur A2 tracée ; DEP-FIN-01 levée et coût complet recalculé ; PO-09 tranché ; PO-05 clos ou décision actée n° 5 réexaminée ; audits CIS et Lynis rejoués sur la production |

J-4 est une décision de mise en production. Elle peut être prononcée avec réserves si un critère non lié à la résilience, à la sécurité ou à l'intégrité des données reste ouvert, à condition que cette réserve soit tracée avec son échéance. Les critères de résilience, de sécurité et d'intégrité ne souffrent aucune réserve.

## 9. Risques de réalisation

| ID | Risque | Effet | Parade | Référence |
| --- | --- | --- | --- | --- |
| R-01 | Promotion PostgreSQL en moins de 10 s non atteinte sans compromettre la sûreté | Décision actée n° 5 à réexaminer | Réglages par palier selon le protocole du §6.3.2 de [02](docs/02-architectures-couplees.md) dès la phase 2 ; décision au plus tard en S11 | NFR-RES-08, PO-05 |
| R-02 | Marge de 197 € sous le plafond support inclus, inférieure à chacun des risques de change et de trafic | Plafond dépassé dès la première dérive | Recalage en phase 4 ; option O-SP3 ; arbitrage porté par PO-09 | NFR-COST-02, §5.9 et §5.10 de [04](docs/04-securite-mitre-finops.md) |
| R-03 | Échec de l'exercice de reprise sur le pilot light réduit | Retour au dimensionnement de S0, coût complet de 15 204 € | Exercice en S11, avec une semaine de marge pour le rejouer ; la résilience prime sur le budget | A2, PO-09 |
| R-04 | Stockage hiérarchisé de Kafka non disponible en version générale | +188 € d'infrastructure | Décision en S12 sur l'état de DEP-03 | O-KTS, DEP-03 |
| R-05 | Latence historique au-delà de 500 ms pour les profils de 1 000 conversations | NFR-PERF-09 non tenue | Mesure préalable en phase 3 ; ajustement du nombre de compartiments par jour et du cache d'index | DEC-29 |
| R-06 | Performance de la bibliothèque MLS sur le terminal de référence | NFR-PERF-06 non tenue | Banc client dès S4 ; déchiffrement par lots dans le Web Worker | DEC-12, DEP-02 |
| R-07 | Génération de 150 000 connexions WebSocket et de 44 000 req/s | Phase 4 incomplète | Infrastructure d'injection préparée dès S8 et répétée à charge réduite en S9 | DEP-04 |
| R-08 | Pénurie de capacité Graviton à Francfort lors de l'exercice | RTO régional dépassé | Pools Karpenter multi-familles, réservation demandée à l'ouverture de l'exercice | DEC-26 |
