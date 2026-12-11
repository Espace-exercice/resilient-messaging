# Plateforme de messagerie résiliente — spécification d'architecture

Ce dépôt contient la spécification d'architecture d'une plateforme de messagerie web résiliente, backend et frontend, utilisable sur des terminaux personnels (BYOD) et sur plusieurs canaux. Il ne contient aucun code d'implémentation : ses livrables sont des documents Markdown et des contrats formels, rédigés pour être exécutés par une équipe hybride de développeurs et d'agents Claude Code.

| Attribut | Valeur |
| --- | --- |
| Avancement | Prompts 1 à 5 livrés : cadrage, exigences non fonctionnelles, architectures couplées, arbitrages de résilience, modèle de données, cinématiques critiques, contrats d'interface, sécurité défensive, modèle FinOps et ADR, puis révision transverse du prompt 5 (révocation des jetons temps réel, résilience de la limitation de débit, arbitrages budgétaires). Le plan de réalisation (`PLAN.md`) est attendu au prompt 6. Le budget d'infrastructure n'est tenu que dans le scénario S2, sous les conditions de PO-08 (§4) |
| Référentiel | [CLAUDE.md](CLAUDE.md), qui prévaut sur tout autre document en cas de divergence |
| Langue | Français ; termes techniques consacrés en anglais |

## 1. Vision

La plateforme doit acheminer des messages chiffrés de bout en bout entre un million d'utilisateurs actifs mensuels, avec une latence de bout en bout inférieure à 200 ms au p99, sans jamais perdre ni dupliquer un message acquitté, y compris lorsque le réseau du terminal est intermittent ou qu'une zone de disponibilité disparaît. Elle doit le faire sur des terminaux qu'elle ne maîtrise pas, sous un budget d'infrastructure de 15 000 € par mois, et en laissant aux équipes la liberté de faire évoluer chaque domaine fonctionnel indépendamment des autres.

Trois partis pris structurent la réponse :

- **log-first** : un message est acquitté dès son écriture répliquée dans Kafka ; la persistance relationnelle et la diffusion temps réel en découlent de manière asynchrone ;
- **offline-first** : le terminal est la référence de l'historique et de la file d'émission, le serveur n'en conserve que le chiffré nécessaire à la remise ;
- **Zero Trust** : chaque requête, chaque appel interne et chaque accès d'exploitation fait l'objet d'une authentification et d'une décision d'accès explicites.

## 2. Démarche Spec-Driven Development

### 2.1 Principes

- La spécification est la source de vérité : le code est dérivé des contrats et des exigences, jamais l'inverse. Un écart constaté en implémentation se corrige d'abord dans la spécification.
- Les contrats formels précèdent le code : [api/openapi.yaml](api/openapi.yaml) (OpenAPI 3.1.0) et [api/asyncapi.yaml](api/asyncapi.yaml) (AsyncAPI 3.0.0) font foi pour les interfaces, les erreurs et les limites.
- Chaque élément est identifié et traçable : une tâche d'implémentation cite les exigences (`NFR-xxx-xx`) qu'elle satisfait et les décisions (`DEC-xx`, `ADR-00x`) qu'elle applique.
- Les valeurs et les noms sont uniques : routes, champs, canaux, topics et objectifs chiffrés sont ceux de [CLAUDE.md](CLAUDE.md) ; toute valeur nouvelle est dérivée et son calcul est écrit à côté.

### 2.2 Séquence de production

| Prompt | Livrables | Objet |
| --- | --- | --- |
| 1 | `README.md`, `docs/01-cadrage-et-nfr.md`, `docs/02-architectures-couplees.md` | Vision, cadrage, exigences, architecture d'ensemble |
| 2 | `docs/03-donnees-et-flux.md` ; révision de `CLAUDE.md`, `docs/01` et `docs/02` | Arbitrages de résilience, modèle de données, partitionnement, Sync Engine, séquences critiques, FMEA |
| 3 | `api/openapi.yaml`, `api/asyncapi.yaml` | Contrats REST et événementiels |
| 4 | `docs/04-securite-mitre-finops.md`, `adr/001` à `adr/003` ; révision de `CLAUDE.md`, `docs/01` à `docs/03` et des contrats | Jetons temps réel, limitation de débit, confidentialité des pointeurs, défense en profondeur, couverture MITRE ATT&CK, modèle FinOps, décisions formalisées |
| 5 | Mise à jour de `README.md` ; révision de `docs/01` à `docs/04`, des ADR et des contrats | Révocation des jetons temps réel, résilience de la limitation de débit, arbitrages budgétaires, cycle de vie des clés de signature, revue d'architecture croisée |
| 6 | `PLAN.md` | Plan de réalisation sur 12 semaines en 4 phases |

### 2.3 Definition of Done d'un livrable de spécification

- Les noms et les valeurs sont conformes aux §3.4 et §4 de [CLAUDE.md](CLAUDE.md) ; toute valeur dérivée montre son calcul.
- Chaque décision structurante porte un identifiant `DEC-xx` et une justification selon les axes Latence, Sécurité, FinOps et Complexité d'implémentation.
- Chaque exigence porte un identifiant stable, un seuil mesurable et une méthode de vérification.
- Les diagrammes sont en Mermaid et passent le parseur officiel.
- Les liens internes sont relatifs et ne pointent que vers des fichiers existants.
- Les contrats passent la validation de leur spécification (OpenAPI 3.1.0, AsyncAPI 3.0.0).

## 3. Synthèse de l'architecture

### 3.1 Quatre plans couplés

```mermaid
flowchart LR
    TERM["Terminaux BYOD"]
    ADM["Poste d'administration"]
    P1["P1 Edge<br/>Anycast DNS, WAF, Cilium L4, Envoy L7"]
    P2["P2 Confiance<br/>Keycloak, OPA, SPIRE, KMS"]
    P3["P3 Services<br/>REST, Centrifugo, Kafka, PostgreSQL, S3"]
    P4["P4 Observation<br/>OpenTelemetry, ClickHouse, Loki, Falco"]
    BAS["WireGuard et Bastion<br/>Suricata"]

    TERM -->|"TLS 1.3, HTTP/3"| P1
    P1 -->|"requêtes autorisées"| P3
    P2 -.->|"jetons, décisions"| P1
    P2 -.->|"SVID, clés"| P3
    P3 -.->|"télémétrie"| P4
    P4 -.->|"quarantaine"| P3
    ADM -->|"UDP 51820"| BAS
    BAS -.->|"administration"| P3
```

| Plan | Responsabilité | Composants |
| --- | --- | --- |
| P1 | Distribution et load balancing edge | Route 53 (Anycast DNS), Global Accelerator, CloudFront pour les seules ressources statiques du client, NLB, Cilium L4 (eBPF, Maglev), Envoy L7 (TLS 1.3, HTTP/3, WAF Coraza, limitation de débit, protections contre l'effet de troupeau) |
| P2 | Authentification, chiffrement et ségrégation | Keycloak (OAuth 2.1 + PKCE, DPoP), OPA, SPIFFE/SPIRE (mTLS intra-cluster), AWS KMS (HSM FIPS 140-3 niveau 3), MLS, VPN WireGuard, Bastion durci, Suricata |
| P3 | Services modulaires et client offline-first | Microservices Node.js/TypeScript par bounded context, Centrifugo en réception seule, Kafka, Redis, PostgreSQL sous Patroni, S3 ; client React/MobX, Sync Engine en Web Worker, IndexedDB chiffré |
| P4 | Journalisation et watchdog | OpenTelemetry, ClickHouse, Loki, Grafana, Falco eBPF avec quarantaine en moins de 2 s, journal d'audit sur S3 Object Lock |

### 3.2 Deux plans d'accès

| Plan d'accès | Population | Entrée | Garanties |
| --- | --- | --- | --- |
| Public BYOD | Utilisateurs finaux, terminaux non maîtrisés | TCP 443 et UDP 443 sur adresses anycast | Zero Trust (NIST SP 800-207), jetons liés au terminal par DPoP, chiffrement de bout en bout MLS, stockage local chiffré |
| Privé / Exploitation | Équipe d'exploitation nominative, postes dédiés | UDP 51820 (WireGuard), puis rebond SSH sur le Bastion | Certificat et MFA, clés éphémères, inspection Suricata, sessions enregistrées, aucune console exposée sur Internet |

### 3.3 Chemin d'un message

1. Le terminal inscrit le message dans sa file locale avec un `client_msg_id`, puis appelle `POST /v1/messages` avec l'en-tête `Idempotency-Key`.
2. Envoy applique le WAF et la limitation de débit, OPA vérifie le jeton et la preuve DPoP, `messaging-api` contrôle l'appartenance et attribue un `msg_id` UUIDv7.
3. Le message est écrit dans le topic `msg` (`acks=all`, `min.insync.replicas=2`), puis acquitté au terminal.
4. `fanout-worker` publie `NewMessage` sur `conversation:{conversation_id}` ; `messaging-writer` persiste par lots dans PostgreSQL. Les terminaux connectés reçoivent l'événement par WebSocket, sur une connexion ouverte avec un jeton temps réel de 300 s à usage unique, contrôlée par `sync-api` à l'établissement puis toutes les 300 s, et fermée activement en cas de révocation (DEC-23) ; à défaut, par long-polling `GET /v1/sync`.
5. Les terminaux destinataires accusent la remise par `POST /v1/delivery-acks` et la lecture par `PUT /v1/conversations/{conversation_id}/read-pointer` ; seuls des pointeurs High-Water Mark monotones sont stockés.

Les décisions structurantes sont indexées au §10 de [02 — Architectures couplées](docs/02-architectures-couplees.md). Trois d'entre elles sont formalisées par des ADR : identifiants et idempotence ([ADR-001](adr/001-uuidv7-et-idempotence.md)), passerelle WebSocket ([ADR-002](adr/002-centrifugo-vs-custom-ws.md)), accès d'exploitation ([ADR-003](adr/003-segregation-vpn-wireguard-bastion-suricata.md)).

## 4. Objectifs chiffrés

| Indicateur | Valeur | Exigences |
| --- | --- | --- |
| Utilisateurs actifs mensuels | 1 000 000 MAU | H-01 |
| Connexions WebSocket simultanées | 150 000 | NFR-SCAL-01 |
| Débit nominal | 5 000 msg/s | NFR-PERF-04 |
| Latence de bout en bout | p99 < 200 ms | NFR-PERF-01 |
| Taille maximale d'un groupe | 500 membres | NFR-SCAL-02 |
| Disponibilité | SLO 99,95 % ; SLA contractuel 99,9 % | NFR-DISP-01, NFR-DISP-02 |
| RPO des données transactionnelles | 0 jusqu'à la perte d'une zone de disponibilité ; ≤ 1 s en cas de perte d'une région | NFR-RES-01 |
| RPO des objets binaires (pièces jointes) | 0 jusqu'à la perte d'une zone de disponibilité ; ≤ 15 min en cas de perte d'une région | NFR-RES-01, NFR-RES-09 |
| RTO | < 10 s pour la promotion du primaire PostgreSQL ; ≤ 60 s pour la perte d'une zone ; ≤ 30 min pour la perte d'une région | NFR-RES-01 |
| Pièces jointes | ≤ 100 Mio par fichier ; URL pré-signées valides 300 s ; purge des objets orphelins après 24 h | NFR-SEC-10 |
| Isolement d'un pod compromis | < 2 s (Falco eBPF) | NFR-SEC-07 |
| Délestage | N1, N2 et N3 à 10 000, 50 000 et 200 000 messages de lag Kafka | NFR-RES-06 |
| Budget d'infrastructure | < 15 000 € par mois, soit < 0,015 € / MAU / mois | NFR-COST-01 |

Les exigences sont définies dans [01 — Cadrage et NFR](docs/01-cadrage-et-nfr.md).

Tenue du budget : le modèle FinOps de [04 — Sécurité, MITRE ATT&CK et FinOps](docs/04-securite-mitre-finops.md) (§5) chiffre le socle S0, qui applique les décisions actées et les leviers d'optimisation (Graviton, KEDA, engagements, persistance par lots, URL pré-signées), à 15 739 € par mois, soit 4,9 % au-dessus du budget. La rétention serveur de 30 jours est maintenue. Le scénario S2 tient le budget à 13 576 € par mois (0,0136 € / MAU / mois) en réduisant le coût de conservation plutôt que sa durée ; il dépend de la levée de la condition suspensive du pilot light réduit et d'une décision d'architecture sur le stockage historique des messages au-delà de 7 jours (PO-08). Le coût complet d'exploitation, support AWS Business compris, s'établit à 14 803 € par mois dans ce scénario ; il est suivi séparément du budget d'infrastructure (NFR-COST-02).

## 5. Socle normatif

| Référence | Objet | Application dans le projet |
| --- | --- | --- |
| IETF RFC 6455 | Protocole WebSocket | Réception temps réel par Centrifugo |
| IETF RFC 8446 | TLS 1.3 | Seule version admise sur les flux externes |
| IETF RFC 9420 | Messaging Layer Security (MLS) | Chiffrement de bout en bout des messages et des clés de pièces jointes |
| IETF RFC 9562 | Identifiants UUID, dont UUIDv7 | `msg_id` attribué par le serveur, `client_msg_id` recommandé |
| OWASP ASVS 5.0 | Exigences de vérification de la sécurité applicative | Niveau 2, niveau 3 pour l'authentification, les sessions et la cryptographie |
| OWASP API Security Top 10 (2023) | Risques propres aux API | Conformité des contrats OpenAPI et AsyncAPI |
| NIST SP 800-207 | Architecture Zero Trust | Plan d'accès Public BYOD |
| MITRE ATT&CK Enterprise | Référentiel de techniques d'attaque | Couverture de T1190, T1528, T1021, T1059, T1567 et T1485 |
| Guides de l'ANSSI | Administration sécurisée des systèmes d'information ; configuration d'un système GNU/Linux ; recommandations de sécurité relatives à TLS ; journalisation | Plan Privé / Exploitation, durcissement du Bastion, configuration TLS, chaîne d'audit |
| ISO/IEC 27001:2022 | Système de management de la sécurité de l'information, annexe A | Matrice de conformité des mesures |
| ISO/IEC 25010:2023 | Modèle de qualité des produits logiciels | Matrice de conformité des caractéristiques de qualité |
| AWS Well-Architected Framework | Bonnes pratiques d'architecture sur AWS, 6 piliers | Matrice de conformité par pilier |

Références complémentaires citées par la spécification : RFC 7636 (PKCE), RFC 8030 (Web Push), RFC 8441 (WebSocket sur HTTP/2), RFC 9000 et RFC 9114 (QUIC et HTTP/3), RFC 9449 (DPoP), RFC 9457 (Problem Details), W3C Trace Context.

## 6. Cartographie du dépôt

| Chemin | Contenu | Prompt | Statut |
| --- | --- | --- | --- |
| [CLAUDE.md](CLAUDE.md) | Référentiel de gouvernance de la spécification | — | Livré, révisé aux prompts 2 (RPO par nature de donnée, principe d'arbitrage), 4 (route des jetons temps réel) et 5 (attribution de la mise à jour du README au prompt 5 et de `PLAN.md` au prompt 6) |
| [README.md](README.md) | Point d'entrée exécutif | 1, mis à jour en 5 | Livré, révisé au prompt 4, mis à jour au prompt 5 |
| [docs/01-cadrage-et-nfr.md](docs/01-cadrage-et-nfr.md) | Périmètre, bounded contexts DDD, exigences non fonctionnelles, SLO/SLA, matrices de conformité | 1 | Livré, révisé aux prompts 2, 4 et 5 |
| [docs/02-architectures-couplees.md](docs/02-architectures-couplees.md) | Vue d'ensemble, 4 plans couplés, plans d'accès, flux réseau, haute disponibilité des données, reprise régionale | 1 | Livré, révisé aux prompts 2, 4 et 5 |
| [docs/03-donnees-et-flux.md](docs/03-donnees-et-flux.md) | Modèle de données, partitionnement, Sync Engine et IndexedDB, séquences critiques, FMEA | 2 | Livré, révisé aux prompts 4 et 5 |
| [api/openapi.yaml](api/openapi.yaml) | Contrat REST public, OpenAPI 3.1.0 | 3 | Livré, révisé aux prompts 4 et 5 |
| [api/asyncapi.yaml](api/asyncapi.yaml) | Contrat événementiel WebSocket et Kafka, AsyncAPI 3.0.0 | 3 | Livré, révisé aux prompts 4 et 5 |
| [docs/04-securite-mitre-finops.md](docs/04-securite-mitre-finops.md) | Défense en profondeur, couverture MITRE ATT&CK, arbitrages de sécurité, modèle FinOps | 4 | Livré, révisé au prompt 5 |
| [adr/001-uuidv7-et-idempotence.md](adr/001-uuidv7-et-idempotence.md) | ADR identifiants et idempotence | 4 | Livré |
| [adr/002-centrifugo-vs-custom-ws.md](adr/002-centrifugo-vs-custom-ws.md) | ADR passerelle WebSocket | 4 | Livré, révisé au prompt 5 |
| [adr/003-segregation-vpn-wireguard-bastion-suricata.md](adr/003-segregation-vpn-wireguard-bastion-suricata.md) | ADR accès d'exploitation | 4 | Livré, révisé au prompt 5 |
| `PLAN.md` | Plan de réalisation sur 12 semaines en 4 phases | 6 | À venir |
| [PROMPT.md](PROMPT.md) | Journal des prompts, tenu manuellement par l'auteur | — | Tenu par l'auteur |

## 7. Conventions d'identifiants

| Préfixe | Objet | Défini dans |
| --- | --- | --- |
| `DEC-xx` | Décision structurante justifiée selon 4 axes | [01](docs/01-cadrage-et-nfr.md), [02](docs/02-architectures-couplees.md), [03](docs/03-donnees-et-flux.md), [04](docs/04-securite-mitre-finops.md) |
| `ADR-001` à `ADR-003` | Décision formalisée dans un fichier dédié de `adr/` | [adr/](adr/) |
| `NFR-xxx-xx` | Exigence non fonctionnelle avec seuil et méthode de vérification | [01](docs/01-cadrage-et-nfr.md) |
| `H-xx` | Hypothèse de dimensionnement | [01](docs/01-cadrage-et-nfr.md) |
| `BC-xx` | Bounded context | [01](docs/01-cadrage-et-nfr.md) |
| `SLI-xx`, `SLO-xx` | Indicateur et objectif de niveau de service | [01](docs/01-cadrage-et-nfr.md) |
| `S-xx` | Scénario de panne, avec RPO et RTO | [01](docs/01-cadrage-et-nfr.md) |
| `F-xx`, `FX-xx` | Flux réseau autorisé, flux explicitement interdit | [02](docs/02-architectures-couplees.md) |
| `PO-xx` | Point ouvert soumis à arbitrage | [01](docs/01-cadrage-et-nfr.md) |
| `FM-xx` | Mode de défaillance de la matrice FMEA | [03](docs/03-donnees-et-flux.md) |
| `S0`, `S2`, `P1-A` à `P1-C` ; `A1`, `A2`, `P1`, `P2` ; `O-xxx` | Scénarios de coût ; leviers d'arbitrage budgétaire ; options de réduction du coût de conservation | [04](docs/04-securite-mitre-finops.md) |
