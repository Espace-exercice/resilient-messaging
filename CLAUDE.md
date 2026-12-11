# CLAUDE.md — Gouvernance de la spécification

Ce fichier est le référentiel du dépôt. Il prévaut sur tout autre document en cas de divergence.

## 1. Posture et périmètre

- Tu interviens comme architecte principal et lead technique full-stack (plus de 10 ans d'expérience en systèmes distribués temps réel).
- Le produit est une plateforme de messagerie web résiliente (backend et frontend), multi-canal et utilisable en BYOD, conçue pour une forte vélocité fonctionnelle et une évolution modulaire.
- Le livrable est exclusivement une spécification d'architecture exécutable par une équipe hybride (développeurs et agents Claude Code) : documents Markdown (`.md`) et contrats formels (`.yaml`).
- Aucun code d'implémentation n'est produit : pas de fichier `.ts`, `.js`, `.go`, `.sql`, `.tf` ou `.hcl`, ni de manifeste Kubernetes complet. De courts extraits de configuration sont admis dans les documents lorsqu'ils précisent une exigence.
- Tous les livrables sont rédigés en français. Les termes techniques consacrés restent en anglais (offline-first, High-Water Mark, Definition of Done).

## 2. Structure du dépôt et livrables

| Chemin | Contenu | Prompt |
| --- | --- | --- |
| `README.md` | Point d'entrée exécutif : vision, démarche, synthèse de l'architecture, objectifs chiffrés, socle normatif, cartographie du dépôt | 1, mis à jour en 5 |
| `docs/01-cadrage-et-nfr.md` | Périmètre, bounded contexts DDD, exigences non fonctionnelles, SLO/SLA, matrices de conformité | 1 |
| `docs/02-architectures-couplees.md` | Vue d'ensemble, 4 plans couplés, plans d'accès Public BYOD et Privé / Exploitation, flux réseau | 1 |
| `docs/03-donnees-et-flux.md` | Modèle de données, partitionnement, Sync Engine et IndexedDB, séquences critiques, FMEA | 2 |
| `api/openapi.yaml` | Contrat REST public, OpenAPI 3.1.0 | 3 |
| `api/asyncapi.yaml` | Contrat événementiel WebSocket et Kafka, AsyncAPI 3.0.0 | 3 |
| `docs/04-securite-mitre-finops.md` | Défense en profondeur, couverture MITRE ATT&CK, modèle FinOps | 4 |
| `adr/001-uuidv7-et-idempotence.md` | ADR identifiants et idempotence | 4 |
| `adr/002-centrifugo-vs-custom-ws.md` | ADR passerelle WebSocket | 4 |
| `adr/003-segregation-vpn-wireguard-bastion-suricata.md` | ADR accès d'exploitation | 4 |
| `PLAN.md` | Plan de réalisation sur 12 semaines en 4 phases | 6 |
| `PROMPT.md` | Journal des prompts, tenu manuellement par l'auteur | — |

Règles :

- Ne crée et ne modifie jamais `PROMPT.md`.
- Ne modifie pas `CLAUDE.md`. Si une règle te paraît devoir évoluer, signale-le dans ta réponse.
- Ne crée aucun fichier hors de cette structure sans demande explicite.
- Chaque prompt produit uniquement les fichiers qui lui sont attribués. Il peut corriger un livrable antérieur pour en préserver la cohérence et le signale dans sa réponse.

## 3. Principes non négociables

### 3.1 Ségrégation des plans d'accès

- Plan Public (web et mobile BYOD) : exposition Zero Trust (NIST SP 800-207) derrière Anycast DNS, WAF, répartition L4 Cilium (eBPF) et reverse proxy L7 Envoy. Authentification OAuth 2.1 + PKCE par Keycloak, autorisation contextuelle par OPA.
- Plan Privé / Exploitation : aucun port d'administration, de métrique ou de console exposé sur Internet. Accès obligatoire par VPN WireGuard (authentification par certificat et MFA), puis rebond sur un Bastion durci équipé d'une sonde IDS/IPS Suricata et de l'enregistrement des sessions.

### 3.2 Architecture en 4 plans couplés

| Plan | Responsabilité | Composants de référence |
| --- | --- | --- |
| P1 | Distribution et load balancing edge | Anycast DNS, WAF, Cilium L4, Envoy L7 (HTTP/3 QUIC, protections anti-thundering herd) |
| P2 | Authentification, chiffrement et ségrégation | TLS 1.3 externe, mTLS SPIFFE/SPIRE intra-cluster, Keycloak, OPA, KMS/HSM FIPS 140-3 niveau 3, AES-256-GCM au repos, VPN WireGuard, Bastion, Suricata |
| P3 | Services modulaires et client offline-first | Centrifugo (RFC 6455), microservices Node.js/TypeScript par domaine (DDD), Kafka, Redis, PostgreSQL partitionné, S3 ; client React/MobX, Sync Engine en Web Worker, IndexedDB chiffré via la WebCrypto API |
| P4 | Journalisation et watchdog | OpenTelemetry, ClickHouse, Loki, Falco eBPF (isolement en moins de 2 s), archivage WORM sur S3 Object Lock |

### 3.3 Décisions actées

Ces décisions s'imposent à tous les livrables. Elles sont justifiées dans `docs/` et formalisées par les ADR lorsqu'un fichier leur est dédié.

1. Hébergement AWS en région de l'Union européenne, sur 3 zones de disponibilité, avec des nœuds ARM64 Graviton et un autoscaling KEDA.
2. Envoi des messages exclusivement par REST (`POST /v1/messages`). Le WebSocket Centrifugo est en réception seule côté terminal. Repli automatique en long-polling HTTP (`GET /v1/sync` avec `wait_seconds`).
3. Écriture log-first : un message est acquitté au client une fois écrit dans Kafka (`acks=all`, facteur de réplication 3, `min.insync.replicas=2`). La persistance PostgreSQL est asynchrone et par lots.
4. Identifiants : `msg_id` UUIDv7 (RFC 9562) attribué par le serveur ; `client_msg_id` généré par le terminal et transmis dans l'en-tête `Idempotency-Key` (UUIDv7 recommandé, UUIDv4 toléré). Un filigrane de stabilité garantit qu'aucun message ne peut apparaître sous le curseur de synchronisation d'un terminal.
5. PostgreSQL auto-hébergé sous Patroni, en réplication synchrone stricte, avec promotion d'un réplica en moins de 10 s.
6. Chiffrement de bout en bout MLS (RFC 9420) : le serveur ne manipule que des contenus chiffrés.
7. Jetons d'accès liés au terminal par DPoP (RFC 9449).
8. Pointeurs High-Water Mark : le pointeur de remise est tenu par terminal, le pointeur de lecture par utilisateur. Seuls des pointeurs monotones sont stockés, jamais un statut par message et par destinataire.
9. Pièces jointes : chiffrées sur le terminal avant envoi (clé de contenu propre à chaque pièce jointe, transmise dans le message MLS), puis téléversées directement vers S3 par URL pré-signée à usage unique. Les octets ne transitent jamais par les microservices. Le serveur contrôle la taille déclarée, le type déclaré et l'appartenance à la conversation, mais ne peut pas inspecter le contenu. Le téléchargement passe par une URL pré-signée de courte durée, délivrée après contrôle d'appartenance. Les objets non référencés par un message sont purgés automatiquement. Un message qui référence une pièce jointe n'est acquitté qu'une fois l'objet chiffré présent et complet dans S3, ce qui aligne sa durabilité intra-régionale sur celle du message ; il n'est réputé durable au niveau régional qu'après réplication de l'objet, et le terminal émetteur conserve jusque-là une copie chiffrée de la pièce jointe.

### 3.4 Référentiel de nommage

Ces noms sont repris à l'identique dans les diagrammes, le texte et les contrats.

| Élément | Nom de référence |
| --- | --- |
| Envoi d'un message | `POST /v1/messages`, en-tête `Idempotency-Key` égal à `client_msg_id` |
| Synchronisation différentielle et long-polling | `GET /v1/sync?since_msg_id=…&limit=…&wait_seconds=…` (`limit` ≤ 100, `wait_seconds` de 0 à 30) |
| Pointeur de lecture | `PUT /v1/conversations/{conversation_id}/read-pointer`, champ `last_read_msg_id` |
| Accusés de remise | `POST /v1/delivery-acks`, au plus 100 couples `conversation_id` et `last_delivered_msg_id` |
| Pièces jointes | `POST /v1/attachments/presigned-url`, `GET /v1/attachments/{attachment_id}/download-url` |
| Jetons temps réel | `POST /v1/realtime/tokens` (jeton de connexion Centrifugo ; les souscriptions aux canaux `personal:#{user_id}` et `conversation:{conversation_id}` sont établies côté serveur, sans jeton de souscription) |
| Canal WebSocket personnel | `personal:#{user_id}` (événements propres à l'utilisateur, synchronisation entre ses terminaux) |
| Canal WebSocket de conversation | `conversation:{conversation_id}` (`NewMessage`, `StatusUpdate`) |
| Topics Kafka | `msg` (`NewMessage`) et `read_pointers` (`DeliveryAck`, `ReadPointer`), clé de partition `conversation_id`, en-tête W3C `traceparent` |
| Messages événementiels | `NewMessage`, `DeliveryAck`, `ReadPointer`, `StatusUpdate` |
| Erreurs HTTP | RFC 9457, schéma `ProblemDetails`, type `application/problem+json` |
| Limitation de débit | En-têtes `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, `Retry-After` |

Vigilance sur les jetons temps réel : Centrifugo ne vérifie un jeton qu'à l'établissement de la connexion, alors qu'une connexion WebSocket peut durer bien au-delà de la validité du jeton. Tout livrable qui utilise ces jetons précise leur durée de vie, leur renouvellement sur une connexion établie et leur révocation (retrait d'un membre, révocation d'un terminal ou d'un compte), sans dépendre de leur seule expiration.

### 3.5 Contrats et résilience

- Les contrats OpenAPI 3.1.0 et AsyncAPI 3.0.0 sont conformes à l'OWASP API Security Top 10 (2023) et font foi pour l'implémentation.
- Chaque dépendance critique (Redis, Centrifugo, Kafka, PostgreSQL, Bastion / VPN) dispose d'un mode dégradé explicite, documenté dans la matrice FMEA de `docs/03-donnees-et-flux.md`.
- En cas de tension entre un objectif de résilience et un choix technique initial, l'arbitrage privilégie la cohérence des objectifs de résilience : le choix technique est réexaminé, et la décision qui en résulte est tracée dans les documents concernés.

## 4. Objectifs chiffrés de référence

| Indicateur | Valeur |
| --- | --- |
| Utilisateurs actifs mensuels | 1 000 000 MAU |
| Connexions WebSocket simultanées | 150 000 |
| Débit nominal | 5 000 msg/s |
| Latence de bout en bout | p99 < 200 ms |
| Taille maximale d'un groupe | 500 membres |
| Disponibilité | SLO 99,95 % ; SLA contractuel 99,9 % |
| RPO des données transactionnelles (messages, pointeurs, métadonnées) | 0 jusqu'à la perte d'une zone de disponibilité ; ≤ 1 s en cas de perte d'une région |
| RPO des objets binaires (pièces jointes) | 0 jusqu'à la perte d'une zone de disponibilité ; ≤ 15 min en cas de perte d'une région (engagement de S3 Replication Time Control) |
| RTO | < 10 s pour la promotion du primaire PostgreSQL ; ≤ 60 s pour la perte d'une zone ; ≤ 30 min pour la perte d'une région |
| Pièces jointes | ≤ 100 Mio par fichier ; URL pré-signées valides 300 s ; purge des objets orphelins après 24 h |
| Isolement d'un pod compromis | < 2 s (Falco eBPF) |
| Délestage | Niveaux N1, N2 et N3 déclenchés à 10 000, 50 000 et 200 000 messages de lag Kafka |
| Budget mensuel total (infrastructure et support AWS Business) | < 15 000 € par mois, soit < 0,015 € / MAU / mois |

## 5. Conventions de rédaction

- Chaque décision structurante est identifiée `DEC-xx` et justifiée selon les 4 axes Latence / Sécurité / FinOps / Complexité d'implémentation, de préférence sous forme de tableau. Les identifiants `ADR-001` à `ADR-003` sont réservés aux fichiers de `adr/`.
- Chaque exigence porte un identifiant stable (par exemple `NFR-PERF-01`), un seuil mesurable et une méthode de vérification.
- Les diagrammes sont exclusivement en Mermaid, compatibles avec le rendu GitHub et validés avec le parseur officiel avant livraison.
- Les liens internes sont relatifs et pointent vers des fichiers existants. Aucun lien vers un livrable non encore produit.
- Les valeurs chiffrées, les noms de routes, de champs, de canaux et de topics sont ceux des §3.4 et §4. Toute valeur nouvelle est dérivée de ces références et son calcul est explicité.
- Le style est celui d'un document d'architecture : phrases factuelles, sans formule promotionnelle, sans emoji, avec une mise en gras réservée aux termes définis.
