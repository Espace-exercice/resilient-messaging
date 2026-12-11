# ADR-002 — Passerelle WebSocket : Centrifugo plutôt qu'une passerelle sur mesure

| Attribut | Valeur |
| --- | --- |
| Statut | Accepté (prompt 4) ; formalise DEC-09 et DEC-23 de [02 — Architectures couplées](../docs/02-architectures-couplees.md) |
| Date | 2026-12-11 |
| Documents liés | [01 — Cadrage et NFR](../docs/01-cadrage-et-nfr.md), [02 — Architectures couplées](../docs/02-architectures-couplees.md), [03 — Données et flux](../docs/03-donnees-et-flux.md), [04 — Sécurité, MITRE ATT&CK et FinOps](../docs/04-securite-mitre-finops.md), [api/asyncapi.yaml](../api/asyncapi.yaml) |

## Contexte

La passerelle temps réel diffuse les messages et les statuts vers les terminaux connectés. Elle est en réception seule : l'envoi passe exclusivement par `POST /v1/messages` (décision actée n° 2). Les exigences à tenir :

| Exigence | Valeur | Référence |
| --- | --- | --- |
| Connexions simultanées | 150 000, et 50 000 reconnexions en 10 s après perte d'une AZ | H-04, NFR-RES-05 |
| Remises | 20 000 trames/s au débit nominal ; diffusion jusqu'à 750 terminaux pour un message | H-14, H-15 |
| Taille d'une trame | Jusqu'à 1,5 Mio pour un message de gestion de groupe MLS (Welcome d'un groupe de 500 membres) | §3.3 de [03](../docs/03-donnees-et-flux.md) |
| Reprise après coupure brève | Sans resynchronisation complète | DEC-09 |
| Jetons | Durée de vie, renouvellement sur connexion établie, révocation active | §3.4 de [CLAUDE.md](../CLAUDE.md), DEC-23 |
| Latence | Segment L7 de 15 ms dans le budget p99 < 200 ms | NFR-PERF-01 |
| Repli | Long-polling `GET /v1/sync` si la passerelle est indisponible | Décision actée n° 2, FM-04 |

## Options considérées

| Option | Description |
| --- | --- |
| W1 | Centrifugo (RFC 6455), moteur Redis, publication client désactivée, publication par l'API serveur |
| W2 | Passerelle sur mesure en Node.js (bibliothèque WebSocket et diffusion par Redis) |
| W3 | Passerelle sur mesure en Go |
| W4 | Amazon API Gateway WebSocket, service managé |

Coût de W4, aux prix publics de Paris du 10 décembre 2026 : 72 M messages × 4 terminaux (H-07, H-13) × 30,4 jours = 8 755 M trames par mois ; 1 000 M × 1,19 $ + 7 755 M × 0,99 $ par million = 8 867 $ ; minutes de connexion, pour une moyenne de 75 000 connexions (la moitié du pic) : 75 000 × 43 800 min × 0,297 $ par million = 976 $ ; total 9 843 $, soit 9 068 € par mois.

| Option | Latence | Sécurité | FinOps | Complexité d'implémentation |
| --- | --- | --- | --- | --- |
| W1 | Serveur écrit en Go, 25 000 connexions par nœud (37 500 après perte d'une AZ) ; historique de 120 s pour la reprise sans resynchronisation | Publication client désactivée ; jetons signés avec expiration et rafraîchissement natifs ; désabonnement et déconnexion par l'API serveur | 6 c7g.xlarge, soit 548 € par mois (§5.4 de [04](../docs/04-securite-mitre-finops.md)) ; historique de 600 Mo dans l'ElastiCache existant | Produit mature, SDK JavaScript fourni ; configuration et exploitation seulement |
| W2 | Boucle d'événements unique par processus : la sérialisation d'une diffusion à 750 terminaux et les trames de 1,5 Mio pèsent sur la latence des autres connexions | Jetons, révocation, quotas de connexion et protections du protocole à écrire et à auditer | Densité de connexions inférieure à W1 : flotte plus nombreuse | Historique, reprise, rafraîchissement des jetons, présence, protocole client et SDK à développer puis maintenir |
| W3 | Comparable à W1 | Même charge de conception et d'audit que W2 | Comparable à W1 | Mêmes développements que W2, dans un langage hors du socle Node.js et TypeScript de l'équipe (§3.2 de [CLAUDE.md](../CLAUDE.md)) |
| W4 | Saut supplémentaire vers un service régional ; une diffusion à 750 terminaux exige 750 appels d'API distincts | Autorisation par IAM ou par fonction d'autorisation | 9 068 € par mois, soit 60 % du budget | Message limité à 128 Kio : les messages de gestion de groupe MLS ne passent pas ; connexions fermées après 2 h, ce qui impose des reconnexions périodiques ; aucun historique |

## Décision

W1 est retenu. Centrifugo est la passerelle WebSocket, en réception seule sur tous les espaces de noms (DEC-09) :

- canaux `personal:#{user_id}` (restreint à son utilisateur par le séparateur `#`) et `conversation:{conversation_id}` (jeton de souscription émis après contrôle d'appartenance) ;
- publication par `fanout-worker` et par `attachments-api` au moyen de l'API serveur gRPC ;
- moteur Redis pour la diffusion entre nœuds et un historique de 120 s et de 100 publications par canal ;
- jetons de connexion et de souscription de 300 s, émis par `POST /v1/realtime/tokens`, renouvelés sur la connexion établie par un appel groupé, révoqués activement par l'API serveur lors du retrait d'un membre ou de la révocation d'un terminal ou d'un compte, l'expiration ne servant que de borne (DEC-23).

## Conséquences

- La plateforme dépend d'un projet libre maintenu hors de l'équipe : les versions sont suivies et testées à chaque mise à jour, et les fonctions utilisées se limitent à celles de l'édition libre.
- Redis devient une dépendance de la diffusion temps réel. Son indisponibilité bascule les terminaux en long-polling (FM-01, FM-02, FM-04 de [03](../docs/03-donnees-et-flux.md)) ; Redis n'étant pas autoritatif, aucune donnée n'est perdue.
- Centrifugo ne vérifiant un jeton qu'à l'établissement de la connexion ou de la souscription, la révocation repose sur des appels explicites à l'API serveur, émis depuis une file persistante par `conversation-api` et `device-registry` ; sans ces appels, elle serait différée jusqu'à 300 s.
- La taille maximale de la file d'envoi par client est relevée au-dessus du plus grand enregistrement (1,5 Mio), faute de quoi un message de gestion de groupe fermerait la connexion du destinataire ; ce réglage est couvert par les tests de charge.
- Le rafraîchissement des jetons représente 500 req/s au pic (H-16, H-24), pris en compte dans le dimensionnement de l'edge et dans la limitation de débit.
