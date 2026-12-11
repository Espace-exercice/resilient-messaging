# ADR-001 — Identifiants UUIDv7 et idempotence de l'envoi

| Attribut | Valeur |
| --- | --- |
| Statut | Accepté (prompt 4) ; formalise la décision actée n° 4 de [CLAUDE.md](../CLAUDE.md) et les décisions DEC-16, DEC-17 et DEC-18 de [03 — Données et flux](../docs/03-donnees-et-flux.md) |
| Date | 2026-12-11 |
| Documents liés | [01 — Cadrage et NFR](../docs/01-cadrage-et-nfr.md), [03 — Données et flux](../docs/03-donnees-et-flux.md), [api/openapi.yaml](../api/openapi.yaml), [api/asyncapi.yaml](../api/asyncapi.yaml) |

## Contexte

Un message reçoit un identifiant qui sert à la fois de clé primaire, d'ordre d'affichage, de curseur de synchronisation (`since_msg_id`), de borne des pointeurs High-Water Mark et de clé de partitionnement journalier de PostgreSQL. Ces usages imposent cinq contraintes :

1. Ordre total et déterministe, identique pour tous les terminaux, sans coordination sur le chemin d'écriture : la capacité installée est de 7 500 msg/s (H-06), répartie sur plusieurs processus `messaging-api` et trois AZ.
2. Curseur sûr : aucun message ne doit pouvoir apparaître sous le curseur d'un terminal (décision actée n° 4), alors que des identifiants attribués par des processus différents deviennent visibles dans un ordre qui n'est pas celui de leur attribution.
3. Écriture log-first (décision actée n° 3) : l'identifiant doit exister avant l'écriture dans Kafka, sans dépendre de PostgreSQL ni de Redis.
4. Rejeu sans doublon : le terminal offline-first réémet depuis sa file d'émission après une coupure, sans savoir si la première tentative a été acceptée.
5. Terminaux non maîtrisés (BYOD) : leur horloge et leurs identifiants ne sont pas dignes de confiance pour ordonner les messages des autres.

## Options considérées

Identifiant du message :

| Option | Description |
| --- | --- |
| I1 | UUIDv7 (RFC 9562) attribué par `messaging-api` à l'acceptation, avec compteur de 12 bits par processus (méthode 1 du §6.2) |
| I2 | Séquence monotone par conversation, tenue par PostgreSQL ou par Redis |
| I3 | Identifiant de 64 bits de type Snowflake : horodatage, numéro de processus, séquence |
| I4 | Identifiant attribué par le terminal et adopté tel quel par le serveur |

| Option | Latence | Sécurité | FinOps | Complexité d'implémentation |
| --- | --- | --- | --- | --- |
| I1 | Génération locale, sans appel réseau | Aucune dépendance au terminal ; l'horodatage révélé est celui de l'acceptation, déjà connu des membres | 16 octets par clé et par entrée d'index | Bibliothèques standard ; monotonie par processus garantie par le compteur ; ordre entre processus par comparaison d'octets |
| I2 | Un aller-retour vers l'autorité de séquence par message, sur le chemin critique | Autorité unique à protéger | Charge d'écriture supplémentaire sur le primaire ou sur Redis | Contredit l'écriture log-first (PostgreSQL) ou rend Redis autoritatif, contre DEC-11 ; ordre limité à une conversation, insuffisant pour un curseur global |
| I3 | Génération locale | Équivalente à I1 | 8 octets par clé | Attribution et bail des numéros de processus à gérer ; format non normalisé ; valeur au-delà de 2⁵³, donc transportée en chaîne côté JavaScript |
| I4 | Aucun aller-retour supplémentaire | Horloge et valeur choisies par un terminal non maîtrisé : ordre manipulable, collisions forgées | Équivalent à I1 | Rompt le filigrane de stabilité, qui repose sur l'horodatage borné par le broker (DEC-16) |

Clé d'idempotence :

| Option | Description |
| --- | --- |
| K1 | `client_msg_id` généré par le terminal et transmis dans l'en-tête `Idempotency-Key` |
| K2 | `client_msg_id` transmis dans le corps de la requête |
| K3 | Aucune clé : déduplication par empreinte du chiffré |

| Option | Latence | Sécurité | FinOps | Complexité d'implémentation |
| --- | --- | --- | --- | --- |
| K1 | Contrôle sur un en-tête, sans lecture du corps | Clé de portée limitée au terminal émetteur : un terminal ne peut pas faire échouer les envois d'un autre | Index sur (`sender_device_id`, `client_msg_id`) dans les partitions existantes | Convention HTTP en cours de normalisation à l'IETF, comprise par les outils ; corps distinct sous la même clé détectable (`422`) |
| K2 | Lecture du corps nécessaire avant toute décision | Équivalente à K1 | Équivalent à K1 | Mélange la sémantique de transport et la charge utile ; non traitable par l'edge |
| K3 | Empreinte d'un chiffré pouvant atteindre 1,5 Mio à chaque requête | Sans objet | Calcul sur chaque requête | Un rechiffrement après changement d'époque MLS produit un chiffré différent : le doublon passe |

## Décision

- I1 et K1 sont retenus. `msg_id` est un UUIDv7 attribué par `messaging-api` ; `client_msg_id` est généré par le terminal à la rédaction et transmis dans l'en-tête `Idempotency-Key` de `POST /v1/messages`. UUIDv7 est recommandé pour `client_msg_id`, pour la localité de l'index de déduplication ; UUIDv4 est toléré, l'unicité n'étant exigée qu'à l'échelle du terminal.
- L'horodatage du `msg_id` sert d'horodatage d'enregistrement Kafka : le broker refuse un enregistrement tardif de plus de 5 s, ce qui permet de calculer le filigrane de stabilité sous lequel aucun message ne peut plus apparaître (DEC-16). Seuls les messages stables font avancer le curseur.
- La table des messages est partitionnée par plage journalière de `msg_id` (DEC-17).
- La déduplication est assurée à trois niveaux : Redis (voie rapide, 24 h), `messaging-writer` (unicité de ce qui est persisté) et le terminal (règle de convergence) (DEC-18).

Ces règles sont détaillées au §2 de [03 — Données et flux](../docs/03-donnees-et-flux.md) et reprises par les contrats : un rejeu reçoit `200` et le `msg_id` d'origine avec `Idempotent-Replayed: true`, une clé réutilisée avec un corps différent reçoit `422`.

## Conséquences

- La synchronisation des horloges devient une exigence de sûreté : l'écart entre nœuds est borné à 1 ms (NFR-OBS-03) et surveillé, car la monotonie des identifiants et le calcul du filigrane en dépendent.
- Le curseur des terminaux avance avec un retard d'environ 15 s, masqué par la diffusion temps réel et par les messages provisoires de `GET /v1/sync`.
- Les clés de 16 octets alourdissent les index par rapport à un entier de 8 octets ; le surcoût est intégré à H-10.
- L'unicité du couple (`sender_device_id`, `client_msg_id`) n'est pas garantie par une contrainte de la base, une table partitionnée imposant d'inclure la clé de partition dans toute contrainte d'unicité : elle repose sur `messaging-writer`, seul consommateur de chaque partition Kafka (DEC-18).
- Un terminal qui rejoue un message après plus de 24 h et après la perte de Redis peut produire un doublon diffusé en temps réel ; la règle de convergence du terminal, identique dans tous les clients, le résorbe.
