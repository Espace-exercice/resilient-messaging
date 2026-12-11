## Prompt 1 — Vision, cadrage et architecture

Nous démarrons la spécification complète d'une plateforme de messagerie web résiliente (backend et frontend), conçue pour une forte vélocité fonctionnelle (BYOD, multi-canal) et une haute sécurité. Aucune implémentation de code applicatif ou d'infrastructure n'est attendue : le livrable est exclusivement une spécification d'architecture exécutable. En respectant strictement la posture, les décisions actées, le référentiel de nommage et les objectifs chiffrés définis dans `CLAUDE.md`, rédige les trois fichiers suivants :

1. `README.md` : point d'entrée exécutif du projet. Présente la démarche Spec-Driven Development, la synthèse de l'architecture en 4 plans couplés et en deux plans d'accès (Public BYOD, Privé / Exploitation), le tableau des objectifs chiffrés, le socle normatif (IETF RFC 6455, 8446, 9420 et 9562 ; OWASP ASVS 5.0 et API Security Top 10 2023 ; NIST SP 800-207 ; guides ANSSI ; ISO/IEC 27001:2022 et 25010:2023 ; AWS Well-Architected Framework) et la cartographie complète du dépôt définie au §2 de `CLAUDE.md`, avec le statut de chaque fichier (livré ou à venir). Ne crée aucun lien vers un fichier qui n'existe pas encore.

2. `docs/01-cadrage-et-nfr.md` : périmètre et hypothèses de dimensionnement, découpage modulaire en bounded contexts DDD (carte des contextes en Mermaid), engagements SLO/SLA chiffrés (latence E2E p99 < 200 ms décomposée en budget par segment, 150 000 connexions WebSocket simultanées, 5 000 msg/s, RPO et RTO par scénario de panne) et matrices de conformité ISO/IEC 25010, ISO/IEC 27001 (annexe A) et AWS Well-Architected (6 piliers).

3. `docs/02-architectures-couplees.md` : diagramme Mermaid global, puis analyse détaillée des 4 plans couplés — P1 Distribution / Load Balancing Edge ; P2 Authentification, chiffrement et ségrégation (VPN WireGuard et Bastion durci avec IDS/IPS Suricata) ; P3 Services modulaires client et backend ; P4 Journalisation et Watchdog Falco eBPF. Distingue explicitement le plan d'accès Public BYOD du plan Privé / Exploitation et fournis la matrice des flux réseau autorisés.

Chaque décision structurante est identifiée `DEC-xx` et justifiée selon les 4 axes Latence / Sécurité / FinOps / Complexité d'implémentation.


## Prompt 2 — Arbitrages, Modèle de données et Cinématiques critiques

### Prompt 2a — Arbitrages de résilience, sécurité et exploitation
1. Concernant les arbitrages demandés et futurs, il faut trancher en faveur de la cohérence des objectifs de résilience plutôt qu'un respect artificiel des choix techniques initiaux. Modifie donc `CLAUDE.md` pour distinguer le RPO des données transactionnelles de celui des objets binaires. On évitera bien sûr de considérer une transaction comme durable avant que la pièce jointe ne le soit selon le niveau de garantie (dans le cas où elle est indispensable à la transaction). 

2. Pour la promotion PostgreSQL on va maintenir l'objectif inférieur à 10 secondes, mais on ne va pas considérer le budget proposé comme validé. 
Attention cependant à un point de vigilance extrême : l'élection d'un nouveau primaire et la disponibilité effective des connexions ne sont pas des évènements parfaitement bornés. Il faudra passer par une validation expérimentale dans les tests de livraison tout en respectant les contraintes de configuration de Patroni ou Kubernetes. Le but est d'éviter de trop réduire les délais de détection pour ne pas provoquer un split-brain ou des promotions intempestives. On reposera donc sur un test de chaos engineering pour affiner ce point là. Si Patroni ne permet pas de tenir le RPO visé on réexaminera la décision n°5 plutôt que de faire des compromis sur la sécurité Postgre.
maintenir l'objectif inférieur à 10 secondes, mais ne pas considérer le budget proposé comme validé. 

3. Concernant les hypothèses que tu as posé on va les conserver en tant que paramètres de dimensionnement et non comme exigences métier strictes.

4. Comme un WAF embarqué dans Envoy n'est pas automatiquement équivalent à un WAF managé il faudra démontré qu'on est d'équerre sur :
- protection OWASP Top 10 ;
- protection contre les attaques automatisées ;
- limitation de débit ;
- protection contre les attaques applicatives ;
- mise à jour des règles ;
- observabilité et traçabilité ;
- résistance aux attaques volumétriques.

L'absence de CDN doit également être justifiée par les besoins de latence, de disponibilité et de distribution géographique.

On va donc pour le moment accepter Envoy comme WAF applicatif, mais ne pas considérer qu'il remplace la protection DDoS réseau ou une infrastructure de distribution.

Concernant les choix techniques non fixés, voici ce que j'attends :
- Pour Kafka :
	- Volumes persistants adaptés ;
	- Réplication inter-AZ ;
	- Stratégie de rééquilibrage ;
	- Supervision des ISR ;
	- Tests de perte de brokers.

- Pour PostgreSQL :
	- Stockage persistant ;
	- Anti-affinité des instances ;
	- Réplication synchrone selon les objectifs RPO ;
	- Patroni et mécanismes de fencing ;
	- Tests de bascule.

- Pour Redis :
	- Multi-AZ ;
	- Stratégie de réplication ;
	- Politique de persistance adaptée ;
	- Comportement explicite en cas de failover.

En résumé il ne faut pas confondre haute disponibilité Kubernetes et haute disponibilité des données.

Concernant le pilot light à Francfort j'accepte. Il faudra formaliser en plus :
- RTO régional cible ;
- Composants maintenus actifs ;
- Capacité de montée en charge ;
- Disponibilité des images et artefacts ;
- Réplication des secrets et configurations ;
- Procédure de bascule DNS/routage ;
- Tests périodiques de reprise.

### Prompt 2b — Modèle de données et Cinématiques critiques

En t'appuyant sur `CLAUDE.md` et sur les 4 plans définis dans `docs/02-architectures-couplees.md`, rédige `docs/03-donnees-et-flux.md`, qui spécifie le modèle de données et les cinématiques critiques du système :

1. Le modèle conceptuel de données : diagramme entité-association Mermaid, stratégie d'identifiants UUIDv7 (RFC 9562 ; `msg_id` attribué par le serveur, `client_msg_id` généré par le terminal, filigrane de stabilité qui borne le curseur de synchronisation), partitionnement PostgreSQL, topics Kafka `msg` et `read_pointers`, et stockage local chiffré IndexedDB via la WebCrypto API (hiérarchie de clés, format des enregistrements).

2. Un diagramme de séquence Mermaid complet du flux nominal : envoi idempotent `POST /v1/messages` (en-tête `Idempotency-Key`), validation à l'edge (TLS, WAF, JWT, OPA), ingestion Kafka `acks=all`, persistance PostgreSQL par lots, diffusion temps réel par Centrifugo sur `conversation:{conversation_id}`, accusés de remise (`POST /v1/delivery-acks`, champ `last_delivered_msg_id`) et agrégation des pointeurs de lecture High-Water Mark (`PUT /v1/conversations/{conversation_id}/read-pointer`, champ `last_read_msg_id`).

3. Un diagramme de séquence Mermaid complet de la reconnexion offline-first : rédaction hors ligne dans l'outbox IndexedDB, reprise réseau avec backoff exponentiel et gigue complète, synchronisation différentielle (`GET /v1/sync?since_msg_id=…&limit=…`), fusion déterministe ordonnée par `msg_id` (UUIDv7), rejeu de l'outbox avec la même `Idempotency-Key` et purge idempotente.

4. Un diagramme de séquence Mermaid du cycle de vie d'une pièce jointe : chiffrement sur le terminal, demande d'URL de téléversement (`POST /v1/attachments/presigned-url`, avec contrôles de taille, de type et d'appartenance à la conversation), téléversement direct vers S3, référence de l'`attachment_id` dans le message envoyé par `POST /v1/messages`, téléchargement par le destinataire (`GET /v1/attachments/{attachment_id}/download-url`), déchiffrement local et purge des objets orphelins.

5. La matrice FMEA de dégradation gracieuse (gravité, occurrence, détectabilité, criticité), qui précise pour chaque défaillance la détection, l'impact et le mécanisme de bascule automatique : Redis ; Centrifugo (bascule en long-polling HTTP via `GET /v1/sync?wait_seconds=…`) ; lag Kafka supérieur à 10 000 messages (autoscaling KEDA et délestage par niveaux) ; perte du primaire PostgreSQL (promotion Patroni en moins de 10 s, RPO = 0) ; indisponibilité de S3 (les messages texte restent opérationnels, les pièces jointes sont mises en file d'attente sur le terminal) ; Bastion / VPN.

Les noms de routes, de champs, de canaux et de topics sont ceux du référentiel de `CLAUDE.md` §3.4 : ils seront repris à l'identique dans les contrats `api/`.

## Prompt 3 — Contrats d'interface formels

À partir des diagrammes de séquence et des exigences de sécurité de `docs/02-architectures-couplees.md` et `docs/03-donnees-et-flux.md`, rédige les contrats d'interface formels du service, en reprenant à l'identique les noms du référentiel de `CLAUDE.md` §3.4 :

1. `api/openapi.yaml` (OpenAPI 3.1.0, YAML strictement valide) :
   - les endpoints REST publics `POST /v1/messages` (en-tête `Idempotency-Key` égal à `client_msg_id` : UUIDv7 recommandé, UUIDv4 toléré), `GET /v1/sync` (curseur `since_msg_id` UUIDv7, `limit` ≤ 100, `wait_seconds` de 0 à 30 pour le repli long-polling), `PUT /v1/conversations/{conversation_id}/read-pointer` (`last_read_msg_id`), `POST /v1/delivery-acks` (lot d'au plus 100 couples `conversation_id` et `last_delivered_msg_id`), `POST /v1/attachments/presigned-url` et `GET /v1/attachments/{attachment_id}/download-url` ;
   - l'application stricte de l'OWASP API Security Top 10 (2023) : schéma de sécurité OAuth 2.1 + PKCE avec jetons liés DPoP ; contrôles anti-BOLA explicités pour chaque opération (API1 ; un non-membre reçoit `404`) ; `additionalProperties: false` sur tous les schémas de requête (API3) ; plafonds sur la pagination, les tailles et les tableaux (API4) ; en-têtes `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` et `Retry-After` ; erreurs standardisées RFC 9457 (`ProblemDetails`, `application/problem+json`).

2. `api/asyncapi.yaml` (AsyncAPI 3.0.0, YAML strictement valide, adresses entre guillemets) :
   - les canaux WebSocket publics Centrifugo `"personal:#{user_id}"` et `"conversation:{conversation_id}"`, en réception seule côté terminal, et les topics Kafka internes `"msg"` et `"read_pointers"` ;
   - les opérations `send` et `receive`, décrites du point de vue de la plateforme, et les messages avec leurs schémas JSON Schema complets `NewMessage`, `DeliveryAck`, `ReadPointer` et `StatusUpdate`, en explicitant la clé de partition Kafka `conversation_id` et l'en-tête de corrélation distribuée W3C `traceparent`.

Les schémas communs aux deux contrats (message, pointeurs) doivent être strictement identiques. Valide les deux fichiers avec les outils officiels (Redocly CLI et `@asyncapi/parser`).

## Prompt 4 — Arbitrages, Sécurité défensive, FinOps et ADR

### Prompt 4a — Arbitrages jetons WebSocket, rate limiting et confidentialité API
1. Ajoute cette route au §3.4 de `CLAUDE.md`. Ajoute une vigilance sur l'utilisation ultérieure des jetons sur le `WebSocket` (durée de vie et révocation à prendre en compte).

2. Les valeurs peuvent être conservées comme hypothèses de capacité pas comme exigences contractuelles. Conserve les donc dans une section dédiée aux hypothèses de dimensionnement. Ajoute cependant des précisions :
- les compteurs doivent être cohérents entre les réplicas API et les AZ ;
- un utilisateur ne doit pas pouvoir contourner les limites en ouvrant plusieurs terminaux;
- en cas de dépassement prévoit une réponse HTTP 429, Retry-After et une politique de reprise côté client.
Il faut que l'on ait 2 niveaux de limitation : un seuil par terminal et un plafond global complémentaire par utilisateur.
On validera toutes les valeurs définitives lors des tests de charge en foncion des percentiles de latence, des taux de rejet et de la consommation de ressource

3. On va passer le `device_id` en facultatif dans les `DeliveryAck` et `ReadPointer` et conserver un schéma commun. Il faut donc ajouter une règle explicite en fonction de la valeur de `device_id` :
- absent signifie que l'information n'est pas divulguée dans le contexte ;
- NULL ne doit pas être utilisé pour représenter la situation précédente ;
- un consommateur ne doit jamais interpréter l'absence comme un terminal inconnu ou supprimé.
Cette protection doit être appliquée côté server au moment de construire la réponse, ce n'est pas au client de masquer ce champ. Enfin, l'autorisation doit être vérifiée au niveau de chaque objet retourné par un `GET /v1/sync`, pas uniquement lors de l'accès global à la ressource.

### Prompt 4b — Sécurité défensive, FinOps et ADR

Complète la spécification par l'analyse de sécurité défensive, le modèle FinOps et les enregistrements de décisions d'architecture (ADR) :

1. Rédige `docs/04-securite-mitre-finops.md`, qui contient :
   - un diagramme Mermaid de défense en profondeur illustrant la ségrégation hermétique entre la surface publique BYOD (WAF, Envoy L7, NetworkPolicies Cilium en refus par défaut, OPA, mTLS SPIFFE/SPIRE, Falco eBPF) et le plan Privé / Exploitation (VPN WireGuard, Bastion durci avec sonde IDS/IPS Suricata et enregistrement des sessions) ;
   - une matrice de couverture MITRE ATT&CK Enterprise pour les techniques T1190, T1528, T1021, T1059, T1567 et T1485, précisant pour chacune le vecteur d'attaque appliqué à notre architecture, les contrôles préventifs, les mécanismes de détection et le temps de réaction automatisé (isolement de pod par Falco eBPF en moins de 2 s) ;
   - un modèle FinOps chiffré pour 1 000 000 MAU et 150 000 connexions WebSocket simultanées : tableau de ventilation mensuelle par poste (compute ARM64/Graviton, Kafka, PostgreSQL, Redis, S3 et egress, observabilité), hypothèses de prix explicites et datées, et démonstration arithmétique que le total reste strictement inférieur à 15 000 € par mois (soit < 0,015 € / MAU / mois) grâce aux instances ARM64, à l'autoscaling KEDA sur le lag Kafka, à la persistance PostgreSQL par lots et au déchargement des médias par URL pré-signées S3.

2. Rédige trois ADR dans `adr/` : `001-uuidv7-et-idempotence.md`, `002-centrifugo-vs-custom-ws.md` et `003-segregation-vpn-wireguard-bastion-suricata.md`. Chaque ADR suit la structure Statut, Contexte, Options considérées, Décision, Conséquences, et compare les options selon les 4 axes de `CLAUDE.md` (Latence, Sécurité, FinOps, Complexité d'implémentation). Les ADR formalisent des décisions déjà prises dans `docs/` : ils ne les contredisent pas et y sont référencés en retour.