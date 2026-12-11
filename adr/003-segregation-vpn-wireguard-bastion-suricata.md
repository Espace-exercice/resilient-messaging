# ADR-003 — Ségrégation de l'accès d'exploitation : WireGuard, Bastion et Suricata

| Attribut | Valeur |
| --- | --- |
| Statut | Accepté (prompt 4), révisé (prompt 5 : mesure du délai de révocation) ; formalise le §3.1 de [CLAUDE.md](../CLAUDE.md) et DEC-08 de [02 — Architectures couplées](../docs/02-architectures-couplees.md) |
| Date | 2026-12-11 |
| Documents liés | [01 — Cadrage et NFR](../docs/01-cadrage-et-nfr.md), [02 — Architectures couplées](../docs/02-architectures-couplees.md), [03 — Données et flux](../docs/03-donnees-et-flux.md), [04 — Sécurité, MITRE ATT&CK et FinOps](../docs/04-securite-mitre-finops.md) |

## Contexte

Le plan Privé / Exploitation donne accès aux consoles et API d'administration : API EKS, Grafana, console Keycloak, API REST Patroni, outils Kafka, API d'administration de Centrifugo, `admin-api`. Exigences :

| Exigence | Référence |
| --- | --- |
| Aucun port d'administration, de métrique ou de console exposé sur Internet | §3.1 de [CLAUDE.md](../CLAUDE.md), NFR-SEC-05 |
| Accès par VPN WireGuard, authentification par certificat et MFA, puis rebond sur un Bastion durci | §3.1 de [CLAUDE.md](../CLAUDE.md), NFR-SEC-06 |
| Inspection IDS/IPS par Suricata et enregistrement des sessions | §3.1 de [CLAUDE.md](../CLAUDE.md), NFR-SEC-06 |
| Traçabilité non répudiable des actions d'exploitation | NFR-OBS-04, DEC-14 |
| Disponibilité de l'accès pendant un incident du plan Public | FM-13, S-09 |

WireGuard n'authentifie que par clés publiques : il ne sait vérifier ni un certificat ni un second facteur. L'exigence de certificat et de MFA doit donc être portée par un composant placé devant lui.

## Options considérées

| Option | Description |
| --- | --- |
| V1 | Portail d'enrôlement sous mTLS et MFA WebAuthn qui délivre des clés de pair WireGuard éphémères de 8 h ; tunnel limité au port SSH du Bastion ; Suricata en coupure ; Bastion durci avec enregistrement des sessions |
| V2 | WireGuard à clés statiques distribuées aux opérateurs, puis Bastion |
| V3 | AWS Client VPN (authentification mutuelle par certificat et fédération SAML avec MFA), puis Bastion |
| V4 | AWS Systems Manager Session Manager, sans VPN ni port exposé |
| V5 | Proxy d'accès à authentification forte exposant les consoles sur Internet |

| Option | Latence | Sécurité | FinOps | Complexité d'implémentation |
| --- | --- | --- | --- | --- |
| V1 | WireGuard dans le noyau, coût négligeable pour l'exploitation | Passerelle muette sans clé ; certificat et MFA exigés à chaque vacation ; clé volée inutilisable après 8 h, tunnel rendu inutilisable en 5 s au plus après une révocation ; inspection en coupure | 2 c7g.medium et 2 m7g.large par région : 108 $ à Paris et 105 $ à Francfort par mois | Portail d'enrôlement à construire ou à adopter ; règles Suricata et revue des enregistrements à intégrer à l'exploitation |
| V2 | Comparable à V1 | Ni certificat ni MFA ; clés de longue durée, révoquées à la main | Comparable à V1, sans portail | Simple, mais non conforme au §3.1 |
| V3 | Protocole OpenVPN en espace utilisateur, débit inférieur à WireGuard | Certificat et MFA natifs ; point d'entrée géré par AWS ; inspection possible derrière le point d'entrée seulement | 2 associations × 730 h × 0,10 $ = 146 $ par mois et par région, hors frais par connexion | Service managé ; non conforme à l'exigence d'un VPN WireGuard |
| V4 | Sans objet | Aucun port exposé ; contrôle par IAM ; pas d'inspection réseau par Suricata, toute la sécurité repose sur IAM | Sans coût de service | Non conforme : ni WireGuard ni inspection en coupure |
| V5 | Accès direct | Consoles joignables depuis Internet, même authentifiées : surface d'attaque des consoles exposée | Variable | Contraire au §3.1 |

## Décision

V1 est retenu (DEC-08) :

1. Le poste d'administration présente son certificat de terminal au portail d'enrôlement, servi par la chaîne edge sur un nom d'hôte qui exige l'authentification mutuelle TLS (F-26) ; l'opérateur s'authentifie par MFA WebAuthn sur le royaume Keycloak `ops`.
2. Le portail enregistre une clé publique WireGuard générée sur le poste, valable 8 h. Les deux passerelles, dans deux AZ, la reçoivent par un flux qu'elles ouvrent vers le portail (F-36) : aucun flux n'est initié vers elles (FX-06).
3. Le tunnel (F-27, UDP 51820) ne donne accès qu'au port SSH du Bastion, à travers Suricata en coupure (F-28). Le Bastion n'est joignable que par ce chemin et ne sort pas vers Internet (FX-05).
4. Depuis le Bastion seulement, l'opérateur atteint les consoles et API d'administration (F-29, F-30) avec une identité nominative ; chaque session est enregistrée et scellée dans le journal d'audit WORM.
5. Une signature Suricata de haute confiance rejette le paquet en coupure et déclenche la révocation de l'accès d'origine : le répondeur du Bastion bloque localement l'adresse de tunnel du pair et ferme ses sessions SSH, puis demande au portail le retrait du pair sur les deux passerelles (F-37, F-36). Le délai de 5 s au plus est mesuré entre l'événement de révocation et l'impossibilité effective d'utiliser le tunnel (NFR-SEC-16, [04](../docs/04-securite-mitre-finops.md), §3.8).

## Conséquences

- Le portail d'enrôlement est un composant de sécurité critique : il est déployé en haute disponibilité, ses décisions sont journalisées, et sa perte n'interrompt pas les tunnels en cours, seulement l'enrôlement de nouvelles vacations.
- Une seconde passerelle active dans une autre AZ et la reconstruction automatisée du Bastion depuis son image durcie en 15 min au plus couvrent FM-13. Les mécanismes autonomes (Patroni, KEDA, Falco, délestage) ne dépendent pas de l'accès d'exploitation.
- La révocation automatique peut couper un opérateur légitime sur un faux positif ; le coût se limite à un nouvel enrôlement, et chaque révocation est notifiée à l'astreinte.
- Les règles Suricata et la revue par échantillonnage des enregistrements de session (NFR-SEC-06) deviennent des tâches récurrentes de l'équipe d'exploitation.
- Le bris de glace reste possible par un compte d'urgence scellé, dont l'usage déclenche une alerte immédiate et exige une double validation.
