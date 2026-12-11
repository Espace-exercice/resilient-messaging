# 02 — Architectures couplées

| Attribut | Valeur |
| --- | --- |
| Statut | Livré (prompt 1), révisé (prompt 2 : arbitrages de résilience ; prompt 4 : jetons temps réel, limitation de débit, clés de signature ; prompt 5 : révocation des jetons temps réel, critères d'acceptation de la limitation de débit, révocation d'un accès d'exploitation, tests de reprise ; prompt 6 : souscriptions temps réel côté serveur uniquement, stockage historique des messages, volumes de `pg-messages`) |
| Référentiel | [CLAUDE.md](../CLAUDE.md) |
| Documents liés | [README.md](../README.md), [01 — Cadrage et NFR](01-cadrage-et-nfr.md), [03 — Données et flux](03-donnees-et-flux.md), [04 — Sécurité, MITRE ATT&CK et FinOps](04-securite-mitre-finops.md), [ADR-002](../adr/002-centrifugo-vs-custom-ws.md), [ADR-003](../adr/003-segregation-vpn-wireguard-bastion-suricata.md) |
| Identifiants introduits | `DEC-03` à `DEC-15`, `DEC-23`, `DEC-24`, `F-xx` (flux autorisés), `FX-xx` (flux interdits) |

Ce document décrit l'assemblage des composants. Il s'appuie sur les hypothèses `H-xx` et les exigences `NFR-xxx-xx` de [01 — Cadrage et NFR](01-cadrage-et-nfr.md). Le modèle de données, le partitionnement et les séquences détaillées relèvent de [03 — Données et flux](03-donnees-et-flux.md) ; les contrats d'interface relèvent de [api/openapi.yaml](../api/openapi.yaml) et [api/asyncapi.yaml](../api/asyncapi.yaml).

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
        CDN["CloudFront<br/>ressources statiques"]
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
    TERM -->|"application web"| CDN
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
| L'accès est accordé par session | Jetons d'accès de 5 min au plus, liés à la clé DPoP du terminal ; jetons temps réel à usage unique de 300 s, connexions revalidées toutes les 300 s (DEC-23). |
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
2. Le portail enregistre une clé publique WireGuard éphémère générée sur le poste, valable 8 h (une vacation d'exploitation). Les passerelles la reçoivent par un flux qu'elles ouvrent elles-mêmes vers le portail (F-36), aucun flux n'étant initié vers elles (FX-06).
3. Le poste établit le tunnel WireGuard. La passerelle ne répond à aucun paquet non authentifié et reste invisible aux balayages.
4. Le tunnel ne donne accès qu'au port SSH du Bastion, à travers Suricata en coupure.
5. Depuis le Bastion, et uniquement depuis lui, l'opérateur atteint les consoles et API d'administration. Chaque session est enregistrée et exportée vers le journal WORM.

## 4. P1 — Distribution et load balancing edge

### 4.1 Composants

| Composant | Rôle | Configuration structurante |
| --- | --- | --- |
| Route 53 | Anycast DNS faisant autorité, signature DNSSEC | Enregistrements de l'API pointant vers les adresses Global Accelerator, que la bascule régionale ne modifie pas ; TTL de 300 s, pour pouvoir activer un chemin de repli en cas d'attaque applicative volumétrique (PO-06) |
| AWS Global Accelerator | Deux adresses IP anycast, entrée sur le réseau AWS au point de présence le plus proche, protection AWS Shield Standard | Groupes de points de terminaison dans les deux régions (DEC-02) ; répartition du trafic à 0 % sur la région de reprise hors bascule |
| Network Load Balancer | Répartition L4 vers les nœuds edge | Écouteurs TCP 443 et UDP 443 ; contrôles de santé toutes les 10 s |
| Cilium | Répartition L4 eBPF (remplacement de kube-proxy, accélération XDP) vers les pods Envoy, politiques réseau par identité | Hachage cohérent Maglev : l'ajout ou le retrait d'un pod Envoy ne redistribue qu'une fraction minimale des connexions longues |
| Envoy (edge) | Terminaison TLS 1.3 et HTTP/3, WAF, limitation de débit, appel d'autorisation OPA, routage vers les services et Centrifugo | Voir §4.2 |
| CloudFront | Distribution des seules ressources statiques du client web (HTML, JavaScript, CSS, module WebAssembly MLS) | Origine S3 privée, fichiers versionnés et immuables, intégrité des sous-ressources et politique de sécurité du contenu strictes (DEC-15) |

### 4.2 Chaîne de traitement dans Envoy

Les filtres s'exécutent dans cet ordre ; une requête rejetée par un filtre n'atteint pas les suivants.

| Ordre | Filtre | Fonction |
| --- | --- | --- |
| 1 | Limitation des nouvelles connexions | Seau à jetons par écouteur, plafonnant le débit global à 5 000 nouvelles connexions/s (NFR-RES-05) |
| 2 | WAF Coraza, règles OWASP CRS | Inspection des en-têtes, de l'URI, des paramètres et de la structure JSON. Les champs portant du chiffré MLS sont exclus de l'inspection : leur contenu est opaque et générerait des faux positifs sans bénéfice |
| 3 | Limitation de débit locale | Par adresse IP source, avant toute authentification |
| 4 | `ext_authz` vers OPA | Vérification du jeton, de la preuve DPoP et du contexte (§5.4) |
| 5 | Limitation de débit globale | Par terminal et par utilisateur, cumulativement, compteurs partagés dans ElastiCache (§4.7, DEC-24) ; en-têtes `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` et `Retry-After` normalisés selon le référentiel |
| 6 | Routage | `/v1/*` vers les services, WebSocket vers Centrifugo, chemins du royaume `public` vers Keycloak |

L'adresse IP source du terminal doit être préservée jusqu'à Envoy pour les filtres 1 et 3. Le mécanisme (préservation native de Global Accelerator ou PROXY protocol v2 sur le NLB) est validé par test en phase 1, en particulier pour le trafic QUIC sur UDP.

### DEC-03 — Chaîne d'entrée Route 53, Global Accelerator, NLB, Cilium, Envoy, sans CDN sur le chemin d'API

Décision : le trafic d'API et de WebSocket du plan Public suit la chaîne Route 53, Global Accelerator, NLB, Cilium, Envoy. Aucun CDN ni pare-feu applicatif managé n'est placé en amont de ce chemin. La protection volumétrique réseau (L3 et L4) est assurée par AWS Shield sur les adresses Global Accelerator, indépendamment du WAF. Les ressources statiques du client suivent un chemin distinct (DEC-15). L'équivalence fonctionnelle du WAF embarqué et la justification de l'absence de CDN sur le chemin d'API sont développées aux §4.5 et §4.6.

| Axe | Justification |
| --- | --- |
| Latence | L'entrée sur le réseau AWS se fait au point de présence le plus proche, ce qui réduit la gigue du segment L1. La terminaison TLS a lieu une seule fois, dans Envoy, ce qui laisse 10 ms au segment L2. |
| Sécurité | Shield Standard couvre les attaques volumétriques L3 et L4 sur les adresses anycast ; la surface exposée se limite à TCP 443 et UDP 443 (NFR-SEC-05). La bascule régionale ne dépend pas des caches DNS. |
| FinOps | Une facturation à la requête deviendrait le premier poste de dépense. Au tarif public d'AWS WAF de 0,6 $ par million de requêtes, 21 000 req/s (H-16) maintenues tout le mois coûteraient 0,6 × 21 000 × 2,6 × 10⁶ s / 10⁶ ≈ 32 800 $ ; avec le rapport pic/moyenne de 6 retenu en H-07, la dépense reste d'environ 5 500 $ par mois, soit plus du tiers du budget, avant tout coût de CDN. Le WAF embarqué ne coûte que du calcul Graviton. |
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

### 4.5 Équivalence fonctionnelle du WAF embarqué

Un WAF embarqué dans Envoy n'est pas équivalent par construction à un WAF managé. Le tableau compare, pour chaque capacité attendue, l'offre managée de référence (AWS WAF et ses groupes de règles managés), la mise en œuvre retenue et l'écart résiduel. Envoy est accepté comme WAF applicatif sous réserve du respect des exigences citées ; il ne remplace ni la protection DDoS réseau ni une infrastructure de distribution.

| Capacité | Référence managée | Mise en œuvre retenue | Écart résiduel et traitement | Vérification |
| --- | --- | --- | --- | --- |
| Protection OWASP Top 10 | Groupes de règles managés : jeu de base, entrées malveillantes connues, injection SQL | Coraza avec OWASP CRS 4, niveau de paranoïa 2 sur les routes d'API ; exclusions limitées aux champs portant du chiffré MLS ; validation des requêtes contre le schéma OpenAPI (types, tailles, champs inconnus refusés) ; autorisation objet dans les services (DEC-06) | Couverture équivalente pour les injections et les entrées malformées ; meilleure sur le respect du contrat grâce à la validation de schéma | Tests dynamiques et jeu de charges OWASP rejoué à chaque version des règles |
| Attaques automatisées | Contrôle des robots, listes de réputation d'adresses IP gérées par AWS, défis CAPTCHA | Listes de réputation publiques importées et rafraîchies toutes les heures ; règles CRS de détection des outils de balayage ; toute route `/v1/*` exige un jeton lié à une clé DPoP, donc un compte et un terminal enregistrés ; détection de force brute et défi anti-automate sur les parcours de connexion et d'inscription Keycloak | Pas d'empreinte comportementale du navigateur équivalente au contrôle des robots managé ; compensé par l'authentification obligatoire et liée au terminal | Campagne semestrielle d'automates : bourrage d'identifiants, énumération de comptes |
| Limitation de débit | Règles de débit par adresse IP ou par clé agrégée | Trois étages : nouvelles connexions par écouteur, débit par adresse IP avant authentification, débit par terminal et par utilisateur après authentification (§4.7, DEC-24) ; en-têtes `RateLimit-*` et `Retry-After` | Équivalent, avec une granularité par terminal que la référence n'offre pas | NFR-SEC-11 ; tests de charge ciblés |
| Attaques applicatives | Règles sur les corps surdimensionnés et les en-têtes anormaux, inspection du corps bornée en taille | Tailles maximales par route issues du contrat OpenAPI ; rejet des méthodes et en-têtes hors contrat ; délais de réception des en-têtes et du corps contre les attaques lentes ; gestionnaire de surcharge d'Envoy | Équivalent ; les attaques lentes sont mieux couvertes par les délais d'Envoy | Tests de robustesse par génération de requêtes à partir du contrat |
| Mise à jour des règles | Mise à jour continue par AWS, sans action de l'exploitant | Version CRS épinglée dans le dépôt ; veille hebdomadaire des publications ; déploiement progressif (détection sur un pod canari, puis blocage) ; patch virtuel d'urgence par règle propre | La charge passe à l'équipe d'exploitation ; délais encadrés par NFR-SEC-12 | NFR-SEC-12 |
| Observabilité et traçabilité | Journaux complets, échantillons de requêtes, métriques par règle | Journal d'audit Coraza (règle, gravité, extrait de requête expurgé de tout jeton) exporté par OpenTelemetry vers Loki ; métriques par règle dans ClickHouse ; corrélation par `traceparent` ; alerte sur variation brutale du taux de blocage | Équivalent | Contrôle mensuel des journaux ; NFR-OBS-01 |
| Résistance aux attaques volumétriques | AWS Shield et capacité d'absorption du CDN en périphérie | L3 et L4 : AWS Shield Standard sur les adresses Global Accelerator, absorption par le réseau AWS. L7 : limitation de débit, gestionnaire de surcharge et autoscaling des pods Envoy, dans la limite de la capacité installée | Écart réel : une inondation HTTP distribuée qui dépasse la capacité de la flotte Envoy n'est pas absorbée en périphérie. Traitement par DEC-25 ([04](04-securite-mitre-finops.md), §4.1) : chemin de repli pré-provisionné CloudFront et AWS WAF ; AWS Shield Advanced non retenu | Exercice semestriel d'activation du chemin de repli |

### 4.6 Absence de CDN sur le chemin d'API

| Besoin | Analyse | Conclusion |
| --- | --- | --- |
| Latence | Les réponses d'API et les trames WebSocket sont propres à chaque utilisateur et chiffrées de bout en bout : aucune n'est cacheable, le taux de succès de cache serait nul. Un CDN ajouterait une terminaison TLS et un saut de proxy sans gain ; Global Accelerator assure déjà l'entrée sur le réseau AWS au plus près du terminal (segment L1), et HTTP/3 jusqu'à Envoy préserve la migration de connexion mobile. | Aucun gain de latence. |
| Disponibilité | Un CDN sur le chemin d'API ajouterait une dépendance et une configuration supplémentaires dans le chemin de chaque requête. Global Accelerator bascule entre régions par répartition du trafic, sans dépendre des caches DNS. La contrepartie est l'absence d'absorption L7 en périphérie. | Aucun gain, hormis l'absorption L7, traitée à part (PO-06). |
| Distribution géographique | La population cible est européenne, servie depuis Paris avec reprise à Francfort ; les utilisateurs hors d'Europe entrent par le point de présence Global Accelerator le plus proche et empruntent le réseau AWS. Les pièces jointes sont chiffrées et servies à quelques destinataires par des URL pré-signées de 300 s : leur mise en cache en périphérie n'apporte rien. | Le besoin de distribution porte sur les ressources statiques du client, traitées par DEC-15. |

Ce choix est réexaminé si la part des utilisateurs situés hors de l'Union européenne dépasse 20 % des MAU (seuil de revue, mesuré par la géolocalisation des points de présence d'entrée).

### DEC-15 — CloudFront pour les ressources statiques du client, et pour elles seules

Décision : les ressources statiques du client web (HTML, JavaScript, CSS, module WebAssembly MLS, polices) sont distribuées par CloudFront depuis un compartiment S3 privé (Origin Access Control), avec des noms de fichiers versionnés et immuables. Le document HTML d'entrée a une durée de cache courte ; les autres fichiers une durée longue. Aucune requête d'API ni connexion WebSocket ne transite par CloudFront. Un groupe d'origines bascule automatiquement vers le compartiment répliqué de Francfort en cas d'erreur de l'origine principale.

| Axe | Justification |
| --- | --- |
| Latence | Le premier chargement est servi en périphérie ; les chargements suivants le sont par le Service Worker, condition de NFR-PERF-07. |
| Sécurité | Contenu public, sans donnée utilisateur ; intégrité des sous-ressources, politique de sécurité du contenu stricte et artefacts de construction signés empêchent la substitution de code. Shield Standard est inclus. |
| FinOps | Volume faible : au plus un chargement par terminal et par jour, soit 500 000 DAU × 1,5 = 750 000 chargements, majoritairement servis par le cache du Service Worker. |
| Complexité d'implémentation | Usage standard de CloudFront ; la chaîne de déploiement publie des fichiers versionnés et invalide le seul document d'entrée. |

### 4.7 Limitation de débit à deux niveaux

Les quotas sont des hypothèses de capacité (H-18 à H-24 dans [01 — Cadrage et NFR](01-cadrage-et-nfr.md), §2.2) ; les règles ci-dessous s'appliquent quelles que soient leurs valeurs (NFR-SEC-11, NFR-SEC-13, NFR-SEC-14, NFR-SEC-17, NFR-PERF-08).

| Sujet | Mise en œuvre |
| --- | --- |
| Point d'application | Deux filtres de limitation globale d'Envoy en série, placés après `ext_authz` : ils n'évaluent que des requêtes authentifiées. OPA transmet à Envoy, sous forme de métadonnées dynamiques, le `user_id` et le `device_id` du jeton vérifié ; aucun en-tête fourni par le client n'entre dans une clé de compteur. |
| Ordre d'évaluation | Le premier filtre applique le quota du terminal (opération, `device_id`) ; seule une requête qu'il a admise atteint le second, qui applique le plafond de l'utilisateur (opération, `user_id`). Une requête refusée par le quota du terminal ne consomme donc pas le plafond de l'utilisateur. |
| Compteurs et atomicité | Service de limitation de débit d'Envoy, 3 réplicas sur les nœuds edge (un par AZ), adossé au cluster ElastiCache (§6.3.3), dans un espace de clés dédié. Fenêtre fixe de 60 s. L'incrément est une opération atomique d'ElastiCache, et la décision porte sur la valeur qu'elle renvoie, sans lecture préalable : aucune mise à jour n'est perdue entre requêtes concurrentes. L'expiration de la clé est posée dans le même envoi groupé. Chaque clé est portée par un seul shard, d'où un compteur unique pour toutes les instances Envoy des trois AZ. |
| Cohérence | Le seul dépassement possible provient des requêtes concurrentes d'une même clé au moment du franchissement de la limite, borné par le nombre de pods Envoy, très inférieur à 1 % des limites de H-18 à H-24 (NFR-SEC-13). Le coût d'un aller-retour intra-régional est inférieur à 1 ms par filtre. |
| Perte d'un nœud ou d'une AZ | Chaque shard ElastiCache a son réplica dans une autre AZ, avec bascule automatique (S-05, ≤ 60 s). Les incréments non encore répliqués au moment de la bascule sont perdus : au pire, une fenêtre de 60 s repart de zéro pour les clés du shard. Pendant la bascule, le comportement d'indisponibilité ci-dessous s'applique. |
| Indisponibilité du comptage | Délai d'attente de 20 ms. Comportement différencié par classe d'opération (§2.2 de [01](01-cadrage-et-nfr.md), extension `x-rate-limit.on_counter_unavailable` du contrat) : opérations sensibles (`POST /v1/attachments/presigned-url`, `POST /v1/realtime/tokens`) refusées en `503` avec `Retry-After` ; opérations dégradables admises sous des seaux locaux par pod Envoy à 50 % des quotas, pour le terminal comme pour l'utilisateur, l'admission globale restant bornée par le délestage N3. Les requêtes d'un terminal empruntant une même connexion, donc un même pod, le quota par terminal reste approché ; le plafond par utilisateur ne l'est plus qu'au nombre de pods près, ce qui est accepté pour la durée d'une bascule. Alerte à l'entrée et à la sortie du mode. |
| Réponse | `429` au format RFC 9457 (type `rate-limited`), `Retry-After` égal au délai restant avant la réinitialisation du compteur dépassé ; `RateLimit-Limit`, `RateLimit-Remaining` et `RateLimit-Reset` décrivent le niveau dont le rapport entre requêtes restantes et limite est le plus faible. Le délestage N2 et N3 (§4.4) répond aussi en `429`, avec le type `load-shedding`. |
| Reprise côté terminal | NFR-SEC-14 : attente de `Retry-After` augmentée d'une gigue de 0 à 20 %, qui désynchronise les terminaux à l'échéance des fenêtres fixes ; file d'émission conservée ; pointeurs regroupés. |
| Tenue en charge | NFR-PERF-08 : à 21 000 req/s (H-16) et à 31 500 req/s, surcoût de latence p99 ≤ 2 ms par rapport au même test sans limitation, 0 erreur du service de limitation, processeur du service ≤ 60 % et d'ElastiCache ≤ 50 %. Le même test est rejoué avec ElastiCache coupé pour vérifier les deux classes de comportement. |
| Reprise régionale | Compteurs non répliqués : ils repartent de zéro à Francfort après une bascule, sans incidence sur la sûreté. |

### DEC-24 — Limitation de débit à deux niveaux, compteurs partagés et identité issue du jeton

Décision : chaque opération est limitée par terminal puis par utilisateur, par deux filtres en série, sur des compteurs atomiques uniques par clé, partagés par toutes les instances Envoy des trois AZ, et dont les clés proviennent exclusivement du jeton vérifié par OPA. En cas d'indisponibilité du comptage, les opérations sensibles sont refusées et les autres admises sous des limites locales explicites.

| Axe | Justification |
| --- | --- |
| Latence | Deux appels au service de limitation par requête authentifiée, chacun inférieur à 1 ms dans la région ; au-delà de 20 ms d'attente, le comportement d'indisponibilité s'applique, ce qui borne l'effet de la limitation sur le budget de latence (NFR-PERF-08). |
| Sécurité | Le plafond par utilisateur interdit de contourner le quota en multipliant les terminaux, et l'évaluation en série isole un terminal défaillant sans pénaliser les autres terminaux de l'utilisateur. Des clés issues du jeton empêchent l'usurpation d'un compteur tiers (OWASP API4 et API6). Les opérations qui ouvrent une capacité coûteuse ou durable ne sont jamais servies sans contrôle. |
| FinOps | Au plus deux opérations ElastiCache par requête, soit 42 000 opérations/s au pic (2 × 21 000 req/s, H-16), absorbées par le cluster existant sans nœud supplémentaire. |
| Complexité d'implémentation | Service de limitation fourni par le projet Envoy, configuration déclarative des descripteurs ; deux filtres à ordonner, normalisation des en-têtes sur le niveau le plus contraint et seaux locaux du mode dégradé à configurer et à tester (phase 2). |

Alternatives écartées : compteurs locaux par pod (quota multiplié par le nombre de pods, incohérence entre AZ) ; limitation par terminal seule (contournement par multiplication des terminaux) ; limitation par adresse IP après authentification (pénalise les réseaux partagés et les opérateurs mobiles à traduction d'adresses) ; refus de toutes les opérations en cas d'indisponibilité du comptage (ElastiCache deviendrait un point unique de défaillance du chemin d'envoi, contraire à DEC-11) ; admission sans limite de toutes les opérations (émission d'URL de téléversement et de connexions sans contrôle).

## 5. P2 — Authentification, chiffrement et ségrégation

### 5.1 Domaines de confiance

| Domaine | Ce qui est authentifié | Mécanisme | Ancre de confiance |
| --- | --- | --- | --- |
| Utilisateur et terminal | La personne et le terminal qu'elle utilise | OAuth 2.1 + PKCE, jeton d'accès lié par DPoP | Keycloak, clés de signature conservées dans Secrets Manager sous une clé KMS (DEC-27) |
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
| Autorité SPIRE, DNSSEC | Clés de signature asymétriques non exportables | ECDSA P-256 |
| Signature des jetons Keycloak et des jetons Centrifugo | Aucune signature par KMS, incompatible avec 1 000 signatures/s au pic : clés générées hors KMS et conservées dans Secrets Manager sous une clé KMS dédiée (DEC-27 dans [04](04-securite-mitre-finops.md)) | ECDSA P-256 |
| Secrets applicatifs | Clé dédiée | Chiffrement des secrets Kubernetes au repos |

Toutes les clés symétriques bénéficient de la rotation annuelle automatique de KMS. Les appels à KMS passent par un point de terminaison VPC.

### 5.7 Accès d'exploitation

- Passerelle WireGuard : deux instances Graviton dans deux AZ, seul composant du plan Privé joignable depuis Internet (UDP 51820). WireGuard n'authentifie que par clés publiques ; l'exigence d'authentification par certificat et MFA est donc portée par le portail d'enrôlement, qui délivre des clés de pair éphémères de 8 h (§3.3).
- Bastion durci : système configuré selon le guide de l'ANSSI pour GNU/Linux au niveau renforcé et selon les recommandations de l'ANSSI relatives à l'administration sécurisée des systèmes d'information. Aucune sortie vers Internet, comptes nominatifs à privilèges temporaires, enregistrement intégral des sessions SSH et `kubectl`, export des enregistrements vers le journal WORM.
- Suricata : en coupure (mode IPS) sur les interfaces d'entrée et de sortie du Bastion ; jeux de règles publics et règles propres (balayage latéral, tunnel SSH détourné, exfiltration) ; blocage pour les signatures de haute confiance, alerte pour les autres ; événements transmis à P4. Une signature de haute confiance déclenche aussi la révocation de l'accès d'origine : blocage local de l'adresse de tunnel du pair et fermeture de ses sessions SSH sur le Bastion, puis retrait du pair sur les deux passerelles (F-37, F-36). L'objectif de 5 s est mesuré entre l'événement de révocation et l'impossibilité effective d'utiliser le tunnel (NFR-SEC-16, [04](04-securite-mitre-finops.md), §3.8).
- Bris de glace : un compte d'urgence par environnement, scellé, dont l'usage déclenche une alerte immédiate et exige une double validation.

### DEC-08 — WireGuard à clés éphémères et Bastion inspecté par Suricata

Décision : l'accès d'exploitation enchaîne un portail d'enrôlement sous mTLS et MFA, un tunnel WireGuard à clé éphémère limité au port SSH du Bastion, puis un Bastion durci inspecté en coupure par Suricata. Elle est formalisée par [ADR-003](../adr/003-segregation-vpn-wireguard-bastion-suricata.md).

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
| `messaging-api` | BC-03 | `POST /v1/messages` | Redis, Kafka (`msg`), `conversation-api`, `attachments-api` (messages avec pièces jointes), `mls-directory` (Commits) | Requêtes par seconde |
| `messaging-writer` | BC-03 | Aucune (consommateur) | Kafka (`msg`), PostgreSQL | Lag du groupe de consommateurs |
| `history-archiver` | BC-03 | Aucune (tâche planifiée quotidienne) | PostgreSQL (`pg-messages`), stockage historique S3, KMS | Planification |
| `sync-api` | BC-04 | `GET /v1/sync`, `POST /v1/delivery-acks`, `PUT /v1/conversations/{conversation_id}/read-pointer`, `POST /v1/realtime/tokens` (émission du jeton de connexion Centrifugo) | PostgreSQL (réplicas), stockage historique S3 (lecture), Redis, Kafka (`read_pointers` en production, `msg` pour le réveil du long-polling) | Requêtes par seconde et requêtes de long-polling en attente |
| `fanout-worker` | BC-04 | Aucune (consommateur) | Kafka (`msg`, `read_pointers`), Centrifugo, PostgreSQL (pointeurs) | Lag du groupe de consommateurs |
| `conversation-api` | BC-02 | API de gestion des conversations et des membres ; API interne d'appartenance | PostgreSQL, Redis | Requêtes par seconde |
| `mls-directory` | BC-05 | Publication et retrait de KeyPackages | PostgreSQL | Requêtes par seconde |
| `device-registry` | BC-01 | Enregistrement et révocation des terminaux | PostgreSQL, Keycloak | Requêtes par seconde |
| `attachments-api` | BC-06 | `POST /v1/attachments/presigned-url`, `GET /v1/attachments/{attachment_id}/download-url` ; API interne de contrôle des pièces jointes | S3 et ses notifications d'événements, PostgreSQL, `conversation-api`, Kafka (`msg`, marquage des références), Centrifugo (durabilité des pièces jointes) | Requêtes par seconde |
| `attachments-janitor` | BC-06 | Aucune (tâche planifiée horaire) | S3, PostgreSQL | Planification |
| `push-worker` | BC-07 | Aucune (consommateur) | Kafka (`msg`), Web Push, APNs, FCM | Lag du groupe de consommateurs |
| `admin-api` | BC-09 | API d'administration, plan Privé uniquement | PostgreSQL, Keycloak | Aucun (2 réplicas fixes) |

Pièces jointes (décision actée n° 9) : `attachments-api` contrôle la taille déclarée (100 Mio au plus), le type déclaré et l'appartenance avant d'émettre une URL de téléversement valable 300 s. Le caractère à usage unique est obtenu par une clé d'objet aléatoire et une écriture conditionnelle (`If-None-Match: *`) incluse dans la signature : une seconde écriture sur la même clé est refusée par S3. Le message MLS qui référence la pièce jointe déclare son `attachment_id` dans ses métadonnées en clair, ce qui permet au serveur de marquer l'objet comme référencé sans accéder au contenu. `attachments-janitor` supprime toutes les heures les objets non référencés depuis plus de 24 h ; une règle de cycle de vie S3 à 2 jours sert de filet de sécurité, la granularité journalière des règles de cycle de vie ne permettant pas de tenir seule le délai de 24 h. Conformément à la décision actée n° 9, `messaging-api` refuse un message dont une pièce jointe n'est pas présente et complète dans S3 ; le terminal émetteur conserve la copie chiffrée jusqu'à la confirmation de la réplication inter-régions (DEC-21 dans [03 — Données et flux](03-donnees-et-flux.md)).

### 6.2 Temps réel

| Canal | Contenu | Contrôle d'accès |
| --- | --- | --- |
| `personal:#{user_id}` | Événements propres à l'utilisateur, dont `ReadPointer` pour la synchronisation entre ses terminaux et `StatusUpdate` de durabilité de ses pièces jointes | Souscrit côté serveur à l'établissement de la connexion, pour le seul utilisateur du jeton  ; le séparateur `#` est conservé dans le nom : il active la restriction native de Centrifugo à l'utilisateur nommé, qui ferait obstacle à une souscription par un tiers si la désactivation des souscriptions côté client était levée par erreur |
| `conversation:{conversation_id}` | `NewMessage`, `StatusUpdate` | Souscrit côté serveur après contrôle d'appartenance par `sync-api`, à l'établissement de la connexion, ou par l'API serveur lorsqu'un membre rejoint la conversation ; désabonnement forcé par l'API serveur lors du retrait d'un membre |

Le jeton de connexion est émis par `POST /v1/realtime/tokens` ; il n'existe pas de jeton de souscription. Centrifugo ne vérifie un jeton qu'à l'établissement de la connexion, alors qu'une connexion peut durer plusieurs heures ; son édition libre ne sait pas non plus invalider un jeton encore valide. La révocation d'une connexion ne révoque donc pas le jeton qui a permis de l'ouvrir (vigilance du §3.4 de [CLAUDE.md](../CLAUDE.md)). Deux scénarios doivent être couverts : fermer immédiatement une connexion établie, et empêcher qu'un ancien jeton ouvre une nouvelle connexion. Centrifugo délègue pour cela toutes les décisions d'accès à `sync-api` par ses proxys de connexion et de rafraîchissement (F-38), et ne détient aucune clé de vérification. Les souscriptions côté client sont désactivées sur tous les espaces de noms (FX-10) : la liste des canaux d'une connexion n'est décidée que par `sync-api` à l'établissement, puis modifiée par l'API serveur, ce qui laisse un seul point de décision d'accès.

| Sujet | Règle |
| --- | --- |
| Jeton de connexion | JWT ECDSA P-256 signé par `sync-api` (DEC-27), durée de vie de 300 s, revendications `sub` (utilisateur), `did` (terminal), `jti` unique, `dver` et `uver` (versions de jetons du terminal et de l'utilisateur), `exp`. Transmis par le terminal dans les données de la commande de connexion, et non dans le champ de jeton natif, afin que Centrifugo l'achemine au proxy. |
| Établissement d'une connexion | Le proxy de connexion de `sync-api` vérifie la signature, `exp`, le statut du terminal (enregistré, non révoqué), puis compare `dver` et `uver` aux versions courantes. Il consomme ensuite le `jti` par une écriture conditionnelle dans ElastiCache, valable jusqu'à `exp` : un jeton est à usage unique. Il renvoie à Centrifugo l'utilisateur, une échéance de connexion à 300 s et la liste des canaux souscrits côté serveur : `personal:#{user_id}` et les canaux `conversation:{conversation_id}` dont l'utilisateur est membre ; il enregistre l'association entre l'identifiant de client Centrifugo et le terminal. |
| Souscriptions | Toutes les souscriptions sont établies côté serveur ; aucun jeton de souscription n'est émis et le terminal ne peut demander aucune souscription. Un membre ajouté à une conversation est souscrit par `conversation-api` au moyen de l'API serveur, depuis la même file persistante que les désabonnements, réessayée jusqu'au succès. Tant que cet appel n'est pas confirmé, le proxy de rafraîchissement ferme la connexion concernée à sa prochaine revalidation ; le terminal se reconnecte et reçoit la liste de canaux à jour. Dans l'intervalle, aucun message n'est perdu : la synchronisation `GET /v1/sync` les renvoie, le WebSocket n'étant qu'une voie rapide. |
| Maintien d'une connexion établie | Toutes les 300 s, le proxy de rafraîchissement revérifie le statut du terminal et les versions, puis prolonge la connexion de 300 s ou la ferme. Le terminal n'intervient pas : aucun renouvellement de jeton ne transite par l'edge. Le proxy ferme aussi la connexion lorsqu'un ajout ou un retrait de membre la concernant n'a pas encore été confirmé par l'API serveur ; le terminal se reconnecte alors avec un jeton neuf et la liste de canaux à jour. |
| Scénario 1 : fermer une connexion établie | Révocation d'un terminal ou d'un compte : `device-registry` incrémente la version concernée et enregistre la révocation, puis demande à Centrifugo la déconnexion des clients du terminal ou de l'utilisateur, avec un code de la plage terminale qui interdit la reconnexion automatique du SDK. Retrait d'un membre : `conversation-api` demande le désabonnement de l'utilisateur du canal. Ces appels partent d'une file persistante et sont réessayés jusqu'à leur succès. Objectif : ≤ 1 s au p99 après l'événement, et ≤ 300 s dans tous les cas, borne garantie par le proxy de rafraîchissement (NFR-SEC-15). |
| Scénario 2 : refuser un ancien jeton | Un jeton émis avant une révocation porte une version périmée et le terminal est marqué révoqué : le proxy de connexion le refuse, dès l'écriture de la révocation, sans attendre son expiration. Un jeton déjà utilisé est refusé par la consommation de son `jti`. Une version globale, incrémentée en cas de compromission de la clé de signature, invalide d'un coup tous les jetons émis. |
| Source des états | Statut des terminaux et versions dans `pg-core` (BC-01), propriété de `device-registry`, recopiés dans ElastiCache par une écriture synchrone avant l'acquittement de la révocation. Si ElastiCache est indisponible, le proxy interroge `device-registry`. |
| Indisponibilité du contrôle | Si `sync-api` ne peut pas statuer (proxy injoignable, statut ou `jti` illisibles), la connexion est refusée et le terminal passe en long-polling `GET /v1/sync`, protégé par DPoP (FM-14 de [03](03-donnees-et-flux.md)). Une erreur du proxy de rafraîchissement ne ferme pas les connexions établies : Centrifugo réessaie, et la révocation reste assurée par l'API serveur. |
| Liaison au terminal | Les jetons ne sont pas liés par DPoP, faute de pouvoir joindre une preuve à l'établissement d'un WebSocket ; ils ne sont émis que par une requête protégée par DPoP, sont à usage unique et ne valent que 300 s. Un jeton dérobé et non encore utilisé ouvre au plus une connexion recevant des contenus chiffrés par MLS, illisibles sans l'état MLS du terminal. |

Charge des proxys : connexion, 500 appels/s en régime établi (tableau 2.1 de [01](01-cadrage-et-nfr.md)) et 5 000 appels/s lors d'une tempête de reconnexions (NFR-RES-05) ; rafraîchissement, 150 000 connexions / 300 s = 500 appels/s. Chaque appel coûte une vérification de signature et deux à trois lectures ElastiCache.

### DEC-23 — Jetons temps réel de 300 s, contrôlés par `sync-api` à l'établissement et au rafraîchissement, révocation active par l'API serveur

Décision : Centrifugo délègue à `sync-api`, par ses proxys de connexion et de rafraîchissement, la vérification des jetons temps réel et le maintien des connexions ; toutes les souscriptions sont établies côté serveur, sans jeton de souscription. Les jetons valent 300 s, sont à usage unique et portent les versions de jetons du terminal et de l'utilisateur. Les connexions sont revalidées toutes les 300 s sans intervention du terminal, fermées activement par l'API serveur lors d'une révocation, et un ancien jeton ne peut plus ouvrir de connexion dès que la révocation est écrite.

| Axe | Justification |
| --- | --- |
| Latence | Le proxy de connexion ajoute quelques millisecondes à l'établissement, hors du chemin de réception. La revalidation périodique se fait entre Centrifugo et `sync-api`, sans fermeture de connexion ni perte de position dans l'historique. |
| Sécurité | Les deux scénarios sont couverts : fermeture d'une connexion établie en 1 s au p99 par l'API serveur, et refus d'un ancien jeton dès la révocation, par la version et le statut du terminal ; un jeton rejoué est refusé par la consommation de son `jti`. La borne de 300 s reste garantie si l'API serveur échoue. Centrifugo ne détient plus aucune clé. Un seul mécanisme d'autorisation : la liste des canaux est décidée par `sync-api` et modifiée par l'API serveur, sans chemin parallèle par jeton de souscription à auditer. |
| FinOps | Les souscriptions côté serveur suppriment la signature d'un jeton par conversation à chaque connexion (jusqu'à 100 par appel dans la version du prompt 4), soit plusieurs centaines de milliers de signatures par seconde lors d'une tempête de reconnexions ; le maintien des connexions ne passe plus par l'edge. Les 1 000 appels/s de proxy en régime établi sont absorbés par la flotte `sync-api`. |
| Complexité d'implémentation | Deux points d'entrée gRPC à écrire dans `sync-api`, sur le contrat de proxy de Centrifugo ; versions de jetons et file persistante des appels d'API serveur dans `device-registry` et `conversation-api`. Le passage du jeton dans les données de la commande de connexion est à valider avec le SDK lors de la phase 2. |

Alternatives écartées : vérification native des jetons par Centrifugo (aucun moyen de refuser un jeton encore valide après une révocation) ; fonctions de révocation de jetons de l'édition commerciale de Centrifugo (dépendance à une licence, contraire au choix de l'édition libre d'ADR-002) ; jeton par conversation à chaque connexion (coût de signature prohibitif lors des tempêtes de reconnexion) ; jeton de souscription en repli de la souscription côté serveur (second chemin d'autorisation, retiré au prompt 6, la fermeture par le proxy de rafraîchissement couvrant le même cas) ; jetons d'une heure (fenêtre d'exposition multipliée par 12).

### DEC-09 — Centrifugo en réception seule, moteur Redis

Décision : Centrifugo est la passerelle WebSocket (RFC 6455). La publication par les clients est désactivée sur tous les espaces de noms : les terminaux envoient exclusivement par `POST /v1/messages` (décision actée n° 2). `fanout-worker` publie par l'API serveur gRPC de Centrifugo ; `attachments-api` n'y publie que les événements de durabilité des pièces jointes, sur `personal:#{user_id}`. Le moteur Redis assure la diffusion entre nœuds Centrifugo et conserve un historique de 120 s et de 100 publications au plus par canal, aligné sur la borne `limit` ≤ 100 de `GET /v1/sync`. Elle est formalisée par [ADR-002](../adr/002-centrifugo-vs-custom-ws.md).

| Axe | Justification |
| --- | --- |
| Latence | Centrifugo, écrit en Go, diffuse vers des dizaines de milliers de connexions par nœud ; le segment L7 dispose de 15 ms. La reprise par historique évite une resynchronisation complète après une coupure brève. |
| Sécurité | Un canal en réception seule ne peut servir à injecter des messages hors du chemin contrôlé (WAF, OPA, idempotence, journalisation). Les souscriptions aux canaux sont établies côté serveur par `sync-api` après contrôle d'appartenance ; le terminal ne peut en demander aucune (DEC-23). |
| FinOps | 150 000 connexions réparties sur 6 nœuds (2 par AZ) représentent 25 000 connexions par nœud, et 37 500 après perte d'une AZ : la flotte reste réduite. L'historique occupe 5 000 msg/s × 120 s × 1 Ko = 600 Mo dans Redis. |
| Complexité d'implémentation | Produit mature, protocole client et SDK JavaScript fournis ; la passerelle n'a pas à être développée ni maintenue. |

### 6.3 Haute disponibilité des données

La haute disponibilité de Kubernetes ne garantit rien pour les données. Un volume EBS est attaché à une AZ : un pod replanifié ne retrouve ses données que dans la même AZ, et un redémarrage ne remplace ni une réplication ni une élection. Chaque système à état porte donc ses propres mécanismes de réplication, d'élection et de protection contre le double primaire ; Kubernetes n'assure que le placement et le redémarrage des processus.

| Composant | Déploiement | Réplication | RPO intra-région | Élection et protection |
| --- | --- | --- | --- | --- |
| Kafka | Opérateur Strimzi, mode KRaft, 3 brokers et 3 contrôleurs (un de chaque par AZ) sur nœuds dédiés | Une réplique par AZ, `acks=all`, `min.insync.replicas=2` | 0 | Élection KRaft, élection non propre interdite |
| PostgreSQL | Patroni en StatefulSet sur nœuds dédiés, 3 membres (un par AZ), DCS etcd dédié à 3 membres ; clusters `pg-messages` (messages, pointeurs) et `pg-core` (conversations, terminaux, pièces jointes, KeyPackages, Keycloak, SPIRE) | Synchrone stricte vers une autre AZ | 0 | Verrou etcd, chien de garde, réplication synchrone stricte (§6.3.2) |
| Redis | Amazon ElastiCache, moteur Redis OSS, mode cluster, Multi-AZ | Asynchrone | Sans objet : aucune donnée de référence (DEC-11) | Bascule automatique ElastiCache |
| S3 | Compartiments par usage, blocage de l'accès public, SSE-KMS | Stockage sur au moins 3 AZ par S3 ; réplication inter-régions | 0 | Sans objet |

#### 6.3.1 Kafka

| Sujet | Exigence |
| --- | --- |
| Volumes persistants | Un volume EBS gp3 par broker, classe de stockage à attachement différé (`WaitForFirstConsumer`), politique de récupération `Retain`, chiffrement KMS. Taille : 1 To par broker. Avec 3 brokers et un facteur de réplication de 3, chaque broker porte une réplique de chaque partition, soit 504 Go (H-12 / 3) ; le doublement couvre la croissance, les rééquilibrages et les dépassements de rétention, avec alerte à 70 % d'occupation. Débit d'écriture par broker : 5 Mo/s au nominal (5 000 msg/s × 1 Ko), 7,5 Mo/s à capacité installée (H-06), très en deçà de la ligne de base gp3 de 125 Mo/s et 3 000 IOPS. Contrôleurs KRaft sur volumes gp3 de faible taille. |
| Réplication inter-AZ | `broker.rack` dérivé de l'étiquette de zone du nœud : chaque partition a une réplique dans chaque AZ. `acks=all` et `min.insync.replicas=2` imposent l'écriture dans 2 AZ avant acquittement ; `unclean.leader.election.enable=false` ; `replica.lag.time.max.ms=10000`, borne reprise par le filigrane de stabilité (DEC-16). Les consommateurs lisent le réplica de leur AZ pour limiter le trafic inter-AZ. |
| Stratégie de rééquilibrage | Cruise Control piloté par Strimzi : propositions calculées en continu, exécution après approbation et hors heures de pointe ; objectifs prioritaires : respect des racks, capacité disque, équilibre des leaders. Débit de réplication plafonné à 50 Mo/s par broker pendant un rééquilibrage, ce qui laisse plus de la moitié de la ligne de base du volume au trafic courant. Redémarrages progressifs : un broker n'est redémarré que si aucune partition ne passe sous `min.insync.replicas` ; aucune maintenance n'est engagée lorsqu'une AZ est déjà dégradée. Le nombre de partitions est fixé à la création et n'est jamais augmenté (DEC-19). |
| Supervision des ISR | `UnderMinIsrPartitionCount` > 0 : astreinte immédiate (écritures refusées sur ces partitions). `OfflinePartitionsCount` > 0 : astreinte immédiate. `ActiveControllerCount` différent de 1 : astreinte immédiate. `UnderReplicatedPartitions` > 0 pendant 5 min : astreinte. Taux anormal de contraction et d'expansion des ISR : ticket. Retard de MirrorMaker 2 > 500 ms : astreinte, au titre du RPO régional. |
| Tests de perte de brokers | (1) Arrêt brutal d'un broker sous 5 000 msg/s : 0 message acquitté perdu (comptage de bout en bout par `client_msg_id`), erreurs producteur exclusivement réessayables, retour nominal < 10 s (S-04). (2) Perte de deux brokers : écritures refusées (`NotEnoughReplicas`), `POST /v1/messages` répond 503 avec `Retry-After`, messages conservés dans les files d'émission, 0 perte. (3) Isolement réseau d'un leader : aucun double leader, seules les écritures non validées sont tronquées. (4) Perte d'un volume : reconstruction de la réplique depuis les autres AZ sous plafond de réplication. (5) Perte d'une AZ : scénario S-07. Campagne à chaque version majeure de Kafka ou de l'opérateur, et chaque trimestre. |

Configuration Kafka imposée par la décision actée n° 3 et par DEC-16 :

```properties
# Producteurs (messaging-api, sync-api)
acks=all
enable.idempotence=true
linger.ms=2

# Topics msg et read_pointers
replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false
message.timestamp.type=CreateTime
message.timestamp.before.max.ms=5000
message.timestamp.after.max.ms=1000

# Brokers
replica.lag.time.max.ms=10000
broker.rack=<identifiant de l'AZ>
replica.selector.class=org.apache.kafka.common.replica.RackAwareReplicaSelector
```

#### 6.3.2 PostgreSQL

| Sujet | Exigence |
| --- | --- |
| Stockage persistant | Deux volumes gp3 par membre : données d'une part, WAL d'autre part, pour isoler la latence d'écriture du WAL, qui conditionne la latence du commit synchrone. `pg-messages` : volumes dimensionnés par la règle d'A1, arbitrée au prompt 6 ([04](04-securite-mitre-finops.md), §5.6) : occupation en régime établi sous l'alerte de capacité de 70 %, extension à chaud à 75 %, seuil critique à 80 %. Avec la fenêtre opérationnelle de 7 jours (DEC-29 de [03](03-donnees-et-flux.md)), 1 150 Go par membre pour 793 Go occupés (8 partitions de 96 Go avec le facteur d'index d'O-IDX, et 25 Go de tables de pointeurs), soit 69 % ; 1 300 Go pour 889 Go (68,4 %) si le facteur mesuré reste à 1,5 (H-10). Si les 30 jours de rétention devaient rester dans PostgreSQL, la même règle donnerait 4 850 Go pour 3 373 Go (69,5 %), atteints par extension à chaud : un volume EBS peut être agrandi mais non réduit, d'où un dimensionnement initial sur la fenêtre de 7 jours; 12 000 IOPS et 500 Mo/s provisionnés. `pg-core` : 500 Go par membre. Politique `Retain`, chiffrement KMS. Archivage continu du WAL et sauvegardes de base vers S3 par pgBackRest (PITR, scénario S-10). |
| Anti-affinité | Un membre par AZ (`topologySpreadConstraints` sur la zone avec `whenUnsatisfiable: DoNotSchedule`), anti-affinité obligatoire par nœud, groupe de nœuds dédié, `PodDisruptionBudget` limité à une indisponibilité. Un membre ne change jamais d'AZ, son volume y étant attaché : la perte d'une AZ retire ce membre jusqu'au retour de l'AZ ou jusqu'à sa reconstruction depuis un autre membre. |
| Réplication synchrone | `synchronous_mode: true`, `synchronous_mode_strict: true`, `synchronous_node_count: 1`, `synchronous_commit: on` : toute transaction validée est écrite dans le WAL de deux AZ, d'où un RPO nul jusqu'à la perte d'une AZ. Seul un réplica synchrone peut être promu. Si les deux réplicas sont indisponibles, le primaire suspend les écritures plutôt que de dégrader le RPO ; l'envoi des messages n'est pas affecté (log-first) et `messaging-writer` reprend au retour d'un réplica. En région de reprise, un standby cluster Patroni asynchrone ; le RPO régional est porté par MirrorMaker 2 (DEC-02). |
| Patroni et fencing | (1) Verrou de leader dans etcd à durée de vie : un primaire qui ne peut renouveler son verrou se rétrograde ; `failsafe_mode` ne le maintient pendant une indisponibilité d'etcd que s'il joint tous les membres par l'API REST Patroni. (2) Chien de garde Linux en mode `required` : si le processus Patroni se fige, le nœud est réinitialisé avant l'expiration du verrou, ce qui empêche un ancien primaire bloqué de reprendre des écritures ; l'accès au périphérique de chien de garde est une exception de privilège limitée au groupe de nœuds PostgreSQL et déclarée dans les règles Falco. (3) La réplication synchrone stricte sert de garde-fou : un ancien primaire isolé ne peut valider aucune transaction faute d'acquittement de son réplica synchrone, désormais promu, et ne peut donc pas diverger avec des données validées. (4) Le routeur ne dirige les connexions que vers le membre qui répond positivement sur `/primary` de l'API REST Patroni. (5) Un ancien primaire est réintégré par `pg_rewind`, jamais automatiquement si son historique a divergé sans contrôle. |
| Tests de bascule | Voir le protocole ci-dessous. |

Budget indicatif de promotion (décision actée n° 5), non validé :

| Étape | Budget indicatif |
| --- | --- |
| Détection de la perte du primaire (expiration du verrou de leader) | ≤ 6 s |
| Promotion du réplica synchrone | ≤ 2 s |
| Réacheminement des connexions et rétablissement des pools côté services | ≤ 2 s |
| Total | < 10 s |

L'élection d'un nouveau primaire et la disponibilité effective des connexions ne sont pas des événements strictement bornés : expiration du verrou, course entre réplicas, rejeu du WAL restant, mise à jour du routeur et rétablissement des pools de connexions s'additionnent avec une variabilité propre. Ce budget est un point de départ, pas un engagement. Les temporisations (`ttl`, `loop_wait`, `retry_timeout`) restent dans les bornes de validation de la version de Patroni retenue et dans les contraintes de Kubernetes ; elles ne sont jamais réduites au point d'exposer à une promotion intempestive ou à un double primaire.

Protocole de validation par chaos engineering (NFR-RES-08, PO-05) :

1. Scénarios : arrêt brutal du pod primaire ; perte du nœud ; isolement réseau de l'AZ du primaire ; perte d'un membre etcd, puis du quorum etcd ; latence disque injectée sur le primaire ; écart d'horloge ; gel du processus Patroni (validation du chien de garde).
2. Démarche : partir des temporisations par défaut de Patroni et les réduire par paliers. À chaque palier, 100 exécutions par scénario sous 5 000 msg/s, avec mesure du délai jusqu'à la première écriture réussie de `messaging-writer`, de la perte éventuelle de transactions validées (comparaison des identifiants) et de l'absence de double primaire.
3. Endurance : le palier candidat subit 72 h de gigue réseau et de latence etcd injectées (jusqu'à 500 ms) sans aucune promotion.
4. Retenue : le palier retenu est le plus court qui satisfait tous les critères. S'il dépasse 10 s, la décision actée n° 5 est réexaminée, sans réduction de la sûreté.

#### 6.3.3 Redis

| Sujet | Exigence |
| --- | --- |
| Multi-AZ | ElastiCache en mode cluster, 2 shards, chacun composé d'un primaire et d'un réplica placés dans des AZ distinctes, bascule automatique Multi-AZ activée. Volume : 7,2 Go de clés d'idempotence, 600 Mo d'historique Centrifugo, cache et compteurs, soit environ 10 Go, répartis pour que chaque nœud reste sous 50 % d'occupation mémoire. |
| Stratégie de réplication | Asynchrone, par construction de Redis : une écriture acquittée par le primaire peut être perdue lors d'une bascule. Ce n'est acceptable que parce qu'aucune donnée Redis n'est de référence (DEC-11). |
| Politique de persistance | Aucune persistance disque : ni AOF ni instantanés automatiques. Restaurer un instantané réintroduirait des données obsolètes (nonces, compteurs, historique) sans bénéfice ; un cache vide après incident est l'état sûr. |
| Comportement des clients | Client en mode cluster, rafraîchissement de la topologie sur redirection, délai de 20 ms par opération au-delà duquel l'usage concerné bascule dans son mode dégradé. |

Comportement explicite en cas de bascule ou de perte :

| Usage | Effet | Comportement |
| --- | --- | --- |
| Idempotence, voie rapide | Clés des dernières secondes perdues | `messaging-api` poursuit sans voie rapide ; un doublon éventuel est éliminé par `messaging-writer` et par la règle de convergence du client (DEC-18) |
| Cache d'appartenance | Absent | Appel direct à `conversation-api` avec plafond de concurrence et disjoncteur ; refus 503 avec `Retry-After` en cas de saturation, jamais d'autorisation par défaut |
| Limitation de débit globale | Compteurs du shard perdus, au plus une fenêtre de 60 s | Opérations sensibles refusées en `503` ; opérations dégradables admises sous des seaux locaux par pod Envoy à 50 % des quotas, admission globale bornée par le délestage N3 (§4.7, DEC-24) |
| Jetons temps réel (`jti` consommés, versions, association client et terminal) | Contrôle impossible | Nouvelles connexions refusées (le moteur Centrifugo est de toute façon indisponible) ; versions et statuts relus auprès de `device-registry` dès le retour d'ElastiCache ; un `jti` perdu lors d'une bascule ne rouvre qu'une fenêtre de 300 s au plus pour un jeton déjà consommé (DEC-23) |
| Nonces DPoP | Nonces inconnus | Réponse 401 avec un nouveau `DPoP-Nonce`, que le client rejoue une fois |
| Moteur Centrifugo | Diffusion entre nœuds interrompue | `fanout-worker` réessaie sur une file bornée ; les terminaux sans reprise possible passent par `GET /v1/sync` |
| Historique Centrifugo | Perdu | Reprise refusée au terminal, resynchronisation par `GET /v1/sync` |
| Réveil du long-polling | Non concerné | `sync-api` est réveillé par la consommation du topic `msg`, indépendante de Redis |

### DEC-10 — Haute disponibilité portée par les systèmes de données, non par Kubernetes

Décision : Kafka (Strimzi, KRaft) et PostgreSQL (Patroni) sont exploités sur des groupes de nœuds EKS Graviton dédiés, mais leur haute disponibilité repose exclusivement sur leurs propres mécanismes : une réplique par AZ, élection, protection contre le double primaire. Kubernetes assure le placement et le redémarrage, jamais la continuité des données. Le DCS de Patroni est un cluster etcd propre, indépendant du plan de contrôle EKS.

| Axe | Justification |
| --- | --- |
| Latence | Lecture Kafka depuis le réplica local ; commit PostgreSQL synchrone vers une seule autre AZ, de l'ordre de la milliseconde ; objectif de promotion < 10 s, hors de portée des offres managées dont la bascule se compte en dizaines de secondes. |
| Sécurité | Brokers et bases font confiance au bundle SPIFFE ; la protection contre le double primaire repose sur plusieurs mécanismes indépendants (verrou, chien de garde, réplication synchrone stricte, routage par rôle). |
| FinOps | Instances Graviton et volumes gp3 dimensionnés à partir de H-10 et H-12, sans surcoût de service managé ; la réplication synchrone stricte ne bloque pas les clients, l'acquittement ayant lieu dans Kafka. |
| Complexité d'implémentation | Deux systèmes à état exploités en propre, avec des opérateurs éprouvés et un DCS séparé pour qu'un incident du plan de contrôle EKS ne déclenche pas de bascule. Les campagnes de perte de brokers et de bascule PostgreSQL sont des conditions de mise en production, exécutées dès la phase 2. |

Alternatives écartées : Amazon MSK (authentification mutuelle limitée à AWS Private CA, MirrorMaker 2 non piloté par le même opérateur) ; Amazon RDS ou Aurora (contraire à la décision actée n° 5, bascule plus lente que l'objectif).

### DEC-11 — Redis managé, non autoritatif et sans persistance

Décision : Redis est fourni par Amazon ElastiCache, en Multi-AZ et sans persistance disque. Il ne porte que des données reconstructibles : cache d'appartenance, voie rapide de l'idempotence (24 h), compteurs de limitation de débit, nonces DPoP, moteur et historique Centrifugo. Le comportement de chaque usage en cas de bascule est spécifié au §6.3.3.

| Axe | Justification |
| --- | --- |
| Latence | Accès sous la milliseconde depuis les services, nécessaire pour tenir les 5 ms du segment L4. |
| Sécurité | La perte ou la purge de Redis n'entraîne ni perte de message ni contournement d'un contrôle : l'idempotence est garantie en dernier ressort par `messaging-writer` et par le client, l'autorisation revient à `conversation-api`. |
| FinOps | Volume borné : 72 000 000 clés d'idempotence par jour (H-07) × 100 octets ≈ 7,2 Go, plus 600 Mo d'historique Centrifugo ; un service managé sur instances Graviton évite d'exploiter un troisième système à état. |
| Complexité d'implémentation | Aucune exploitation de la haute disponibilité de Redis ; le mode dégradé de chaque usage consiste à contourner le cache, ce qui se teste simplement. |

### 6.4 Client offline-first

| Composant | Exécution | Responsabilité |
| --- | --- | --- |
| Interface React/MobX | Fil principal | Rendu, état d'affichage observable, aucune opération réseau ni cryptographique |
| Sync Engine | Web Worker dédié | Connexion Centrifugo, repli en long-polling, `GET /v1/sync`, file d'émission, accusés de remise et pointeur de lecture, déchiffrement et chiffrement MLS (bibliothèque compilée en WebAssembly, choisie en phase 1) |
| Stockage local | IndexedDB | Messages, conversations, état MLS et file d'émission, chiffrés en AES-256-GCM par une clé WebCrypto non extractible |
| Service Worker | Navigateur | Réception Web Push, cache de l'application pour le démarrage hors ligne |

Coordination entre onglets : un seul onglet par profil de navigateur détient la connexion WebSocket, désigné par l'API Web Locks ; les autres onglets reçoivent les événements par `BroadcastChannel`. Le nombre de connexions reste ainsi égal au nombre de terminaux, base du dimensionnement à 150 000 connexions.

File d'émission : chaque message rédigé reçoit un `client_msg_id` UUIDv7 et est inscrit dans IndexedDB avant toute tentative réseau. Le Sync Engine rejoue `POST /v1/messages` avec le même en-tête `Idempotency-Key` jusqu'à obtenir un `msg_id`, selon l'attente exponentielle du §4.3 ; l'entrée n'est purgée qu'une fois le message confirmé par une réponse de synchronisation stable ([03 — Données et flux](03-donnees-et-flux.md)).

### DEC-12 — Sync Engine en Web Worker et stockage local chiffré

Décision : toute la logique réseau, cryptographique et de synchronisation du client s'exécute dans un Web Worker, l'interface ne recevant que des objets déchiffrés destinés à l'affichage. Le stockage local est chiffré par une clé non extractible.

| Axe | Justification |
| --- | --- |
| Latence | Le déchiffrement MLS et les écritures IndexedDB ne bloquent pas le fil d'interface (NFR-PERF-06) ; le démarrage hors ligne lit directement le stockage local (NFR-PERF-07). |
| Sécurité | Une clé non extractible ne peut être exfiltrée par un script injecté, et sa suppression rend les données illisibles. Le modèle de menace couvre la récupération des fichiers du profil après déconnexion, pas un terminal compromis en cours de session (risque résiduel du §3.2). |
| FinOps | L'onglet leader divise le nombre de connexions par le nombre d'onglets ouverts ; la file locale lisse les rafales de reconnexion. |
| Complexité d'implémentation | La frontière entre Worker et interface impose un protocole de messages interne, spécifié dans [03 — Données et flux](03-donnees-et-flux.md) ; les API Web Locks et `BroadcastChannel` sont disponibles sur les navigateurs de NFR-COMP-01. |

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
| F-31 | Terminal | CloudFront | TCP 443, UDP 443 | Public | TLS 1.3 ; ressources publiques | Ressources statiques du client web (DEC-15) |
| F-32 | CloudFront | S3, compartiment des ressources statiques | TCP 443 | Public | Origin Access Control | Origine privée de la distribution |
| F-33 | Notifications d'événements S3 | `attachments-api`, via une file d'attente | TCP 443 via point de terminaison VPC | Interne | IAM | Confirmation de téléversement et de réplication des pièces jointes |
| F-34 | `messaging-api` | `attachments-api`, `mls-directory` | TCP 8443 | Interne | mTLS SPIFFE | Contrôle des pièces jointes référencées ; sérialisation des Commits MLS |
| F-35 | `attachments-api` | Centrifugo | gRPC 10000 | Interne | mTLS SPIFFE | Événements de durabilité des pièces jointes sur `personal:#{user_id}` |
| F-36 | Passerelle WireGuard | Portail d'enrôlement | TCP 8443, flux gRPC ouvert par la passerelle | Privé | mTLS, certificat d'instance de la passerelle | Réception des clés de pair accordées et révoquées |
| F-37 | Bastion (répondeur Suricata) | Portail d'enrôlement | TCP 8443 | Privé | mTLS, certificat d'instance du Bastion, droit limité à la révocation | Révocation automatique d'un pair WireGuard sur alerte Suricata, après le blocage local sur le Bastion ([04](04-securite-mitre-finops.md), §3.8) |
| F-38 | Centrifugo | `sync-api` | TCP 8443 (gRPC) | Public | mTLS SPIFFE | Proxys de connexion et de rafraîchissement : vérification des jetons temps réel, revalidation des connexions (DEC-23) |
| F-39 | `conversation-api`, `device-registry` | Centrifugo | gRPC 10000 | Interne | mTLS SPIFFE | API serveur : souscription et désabonnement lors des changements d'appartenance, déconnexion lors d'une révocation (DEC-23) |
| F-40 | `history-archiver` | S3 (stockage historique), KMS | TCP 443 via points de terminaison VPC | Interne | IAM (identité de pod EKS) ; écriture conditionnelle sans écrasement, aucun droit de suppression | Archivage quotidien d'une partition de messages (DEC-29) |
| F-41 | `sync-api` | S3 (stockage historique), KMS | TCP 443 via points de terminaison VPC | Interne | IAM (identité de pod EKS) ; lecture seule du préfixe des objets | Synchronisation des curseurs de plus de 7 jours (DEC-29) |

### 9.2 Flux explicitement interdits

| ID | Flux interdit | Contrôle |
| --- | --- | --- |
| FX-01 | Internet vers tout port autre que TCP 443 et UDP 443 du NLB et UDP 51820 de WireGuard | Groupes de sécurité et listes de contrôle d'accès réseau ; balayage externe continu (NFR-SEC-05) |
| FX-02 | Internet vers l'API EKS | Point de terminaison public désactivé |
| FX-03 | Plan Public vers une console ou une API d'administration (console Keycloak, royaume `ops`, Grafana, Patroni, Centrifugo, Kafka, `admin-api`) | Absence de route dans Envoy ; politiques Cilium par identité |
| FX-04 | Services applicatifs vers Internet, hors F-17 et F-18 | Politiques Cilium par nom de domaine |
| FX-05 | Bastion vers Internet | Groupe de sécurité sans règle sortante vers Internet ; blocage Suricata |
| FX-06 | Toute charge de travail vers le Bastion ou la passerelle WireGuard | Groupes de sécurité et politiques Cilium |
| FX-07 | Un service vers le schéma de données d'un autre contexte, hors vue de synchronisation publiée par BC-03 (lecture seule par `sync-api`, DEC-22) | Rôles PostgreSQL par contexte ; politiques Cilium par identité SPIFFE |
| FX-08 | Terminal vers une publication Centrifugo | Publication client désactivée sur tous les espaces de noms (DEC-09) |
| FX-09 | Région de reprise vers la région primaire en écriture applicative | Interconnexion limitée aux flux de réplication F-19 et F-20 |
| FX-10 | Terminal vers une souscription Centrifugo | Souscription côté client désactivée sur tous les espaces de noms ; canaux attribués par le seul proxy de connexion et par l'API serveur (DEC-23) |
| FX-11 | Toute identité vers la suppression ou l'écrasement d'un objet du stockage historique | Politique du compartiment : suppression refusée à toute identité, écriture conditionnelle imposée ; seule la règle de cycle de vie supprime (DEC-29) |

## 10. Index des décisions

| ID | Décision | Document |
| --- | --- | --- |
| DEC-01 | Un service déployable par responsabilité, données privées par contexte | [01 — Cadrage et NFR](01-cadrage-et-nfr.md) |
| DEC-02 | Région primaire à Paris, région de reprise à Francfort en pilot light | [01 — Cadrage et NFR](01-cadrage-et-nfr.md) |
| DEC-03 | Chaîne d'entrée Route 53, Global Accelerator, NLB, Cilium, Envoy, sans CDN sur le chemin d'API | Ce document, §4 |
| DEC-04 | Terminaison TLS 1.3 et HTTP/3 dans Envoy, WebSocket sur TCP | Ce document, §4 |
| DEC-05 | Délestage gradué piloté par le lag Kafka | Ce document, §4 |
| DEC-06 | Autorisation en deux étages | Ce document, §5 |
| DEC-07 | mTLS par proxy adjacent Envoy alimenté par SPIRE, TLS natif pour les protocoles de données | Ce document, §5 |
| DEC-08 | WireGuard à clés éphémères et Bastion inspecté par Suricata | Ce document, §5 |
| DEC-09 | Centrifugo en réception seule, moteur Redis | Ce document, §6 |
| DEC-10 | Haute disponibilité portée par les systèmes de données, non par Kubernetes | Ce document, §6 |
| DEC-11 | Redis managé, non autoritatif et sans persistance | Ce document, §6 |
| DEC-12 | Sync Engine en Web Worker et stockage local chiffré | Ce document, §6 |
| DEC-13 | Réponse automatique par quarantaine réseau plutôt que par suppression du pod | Ce document, §7 |
| DEC-14 | Journal d'audit WORM séparé des journaux opérationnels | Ce document, §7 |
| DEC-15 | CloudFront pour les ressources statiques du client, et pour elles seules | Ce document, §4 |
| DEC-16 | Filigrane de stabilité borné par l'horodatage Kafka | [03 — Données et flux](03-donnees-et-flux.md) |
| DEC-17 | Partitionnement des messages par plage journalière de `msg_id` | [03 — Données et flux](03-donnees-et-flux.md) |
| DEC-18 | Déduplication à trois niveaux et règle de convergence du client | [03 — Données et flux](03-donnees-et-flux.md) |
| DEC-19 | 48 partitions par topic, fixées à la création | [03 — Données et flux](03-donnees-et-flux.md) |
| DEC-20 | Hiérarchie de clés du stockage local | [03 — Données et flux](03-donnees-et-flux.md) |
| DEC-21 | Durabilité couplée d'un message et de ses pièces jointes | [03 — Données et flux](03-donnees-et-flux.md) |
| DEC-22 | Synchronisation servie par les réplicas à travers une vue publiée | [03 — Données et flux](03-donnees-et-flux.md) |
| DEC-23 | Jetons temps réel de 300 s, contrôlés par `sync-api` à l'établissement et au rafraîchissement, révocation active par l'API serveur | Ce document, §6 |
| DEC-24 | Limitation de débit à deux niveaux, compteurs partagés et identité issue du jeton | Ce document, §4 |
| DEC-25 | Protection volumétrique L7 par Shield Standard et chemin de repli pré-provisionné | [04 — Sécurité, MITRE ATT&CK et FinOps](04-securite-mitre-finops.md) |
| DEC-26 | Pas de réservation de capacité permanente en région de reprise | [04 — Sécurité, MITRE ATT&CK et FinOps](04-securite-mitre-finops.md) |
| DEC-27 | Clés de signature des jetons hors KMS, protégées par une clé KMS | [04 — Sécurité, MITRE ATT&CK et FinOps](04-securite-mitre-finops.md) |
| DEC-28 | Politique d'engagement et d'optimisation du socle d'infrastructure | [04 — Sécurité, MITRE ATT&CK et FinOps](04-securite-mitre-finops.md) |
| DEC-29 | Fenêtre opérationnelle de 7 jours dans PostgreSQL, stockage historique sur S3 au-delà | [03 — Données et flux](03-donnees-et-flux.md) |

## 11. Reprise régionale (pilot light)

Ce paragraphe formalise DEC-02 : région primaire `eu-west-3` (Paris), région de reprise `eu-central-1` (Francfort).

### 11.1 Objectifs et budget

| Grandeur | Cible | Origine |
| --- | --- | --- |
| RTO régional | ≤ 30 min | §4 de [CLAUDE.md](../CLAUDE.md) |
| RPO des données transactionnelles | ≤ 1 s | §4 de [CLAUDE.md](../CLAUDE.md) |
| RPO des objets binaires | ≤ 15 min | §4 de [CLAUDE.md](../CLAUDE.md) |
| Capacité après bascule | 5 000 msg/s et 150 000 connexions à l'issue du RTO | Objectifs du §4 appliqués à la région de reprise |

| Phase | Budget | Contenu |
| --- | --- | --- |
| Détection et décision | ≤ 10 min | Alerte de perte régionale (sondes synthétiques externes et depuis Francfort), critères de déclaration, décision du responsable d'incident |
| Isolement et promotion des données | ≤ 10 min | Arrêt de la réplication, promotion PostgreSQL, ouverture des topics à l'écriture, recalcul du filigrane de stabilité |
| Montée en charge et bascule du trafic | ≤ 10 min | Extension des flottes, répartition du trafic Global Accelerator, vérification des SLI |

### 11.2 Composants maintenus actifs

| Composant | État permanent à Francfort | État après bascule |
| --- | --- | --- |
| Réseau | VPC sur 3 AZ, points de terminaison VPC, passerelles NAT | Inchangé |
| EKS | Plan de contrôle et groupe de nœuds système : Cilium, SPIRE, KEDA, opérateurs Strimzi et Patroni, cert-manager, contrôleur GitOps | Groupes de nœuds edge, applicatifs et données étendus par Karpenter |
| Kafka | 3 brokers recevant MirrorMaker 2, dimensionnés pour le débit nominal ; rétention locale de 24 h, le standby PostgreSQL ne présentant qu'un retard inférieur à la seconde (DEC-28) | Topics ouverts à l'écriture, rétention rétablie à 7 jours (H-11), volumes étendus à chaud |
| PostgreSQL | Standby cluster Patroni, 2 membres sur 2 AZ, etcd à 3 membres | Promotion, ajout d'un troisième membre, réplication synchrone stricte |
| Redis | Cluster ElastiCache réduit | Extension en ligne ; dans l'intervalle, modes dégradés du §6.3.3 |
| Services, Envoy, OPA, Centrifugo, Keycloak | Aucun réplica ; images présentes et manifestes synchronisés | Démarrés par la superposition GitOps de bascule |
| S3 | Compartiments répliqués : pièces jointes, stockage historique des messages (DEC-29), ressources statiques, bundles OPA et règles | Origines locales ; `sync-api` lit la réplique locale du stockage historique |
| KMS | Clés multirégionales répliquées | Utilisées localement |
| Global Accelerator | Groupe de points de terminaison configuré, répartition du trafic à 0 % | 100 % |
| Accès d'exploitation | Passerelles WireGuard et Bastion actifs | Inchangé ; indispensable pour conduire la bascule |
| P4 | Collecteur OpenTelemetry et Loki réduits, Falco sur les nœuds existants | Extension |
| Journal d'audit | Compartiment Object Lock du compte de journalisation, répliqué | Inchangé |

### 11.3 Capacité de montée en charge

- Karpenter dispose de pools de nœuds multi-familles Graviton, pour ne pas dépendre de la disponibilité d'un seul type d'instance. Les nœuds sont créés par vagues : edge et Centrifugo d'abord, puis API, puis consommateurs.
- Les images sont tirées du registre ECR local ; leur taille est surveillée pour que le démarrage d'un pod reste inférieur à 1 min sur un nœud neuf.
- Pendant la montée en charge, le niveau de délestage N3 plafonne l'admission à la capacité disponible ; la reconnexion de 150 000 terminaux prend 30 s au plafond de 5 000 connexions/s (§4.3).
- Risque résiduel : une pénurie de capacité EC2 Graviton dans la région de reprise, en cas de bascule simultanée d'autres clients AWS. Arbitrage DEC-26 ([04](04-securite-mitre-finops.md), §4.2) : pas de réservation permanente ; une réservation de capacité à la demande est demandée dès la déclaration de l'incident (§11.6, étape 1) et les pools Karpenter couvrent au moins six familles Graviton.

### 11.4 Disponibilité des images et artefacts

- Réplication inter-régions de tous les dépôts ECR. La chaîne de déploiement vérifie, avant toute mise en production à Paris, la présence du même condensé d'image dans le registre de Francfort ; l'absence est bloquante (NFR-RES-10).
- Manifestes versionnés dans le dépôt Git et publiés en artefacts OCI répliqués ; le contrôleur GitOps de Francfort est synchronisé en permanence sur la superposition de reprise.
- Signature des images vérifiée dans les deux régions par la même politique d'admission, avec des clés de vérification répliquées.
- Aucune dépendance à un registre public à l'exécution : le cache d'images amont est lui-même répliqué.
- Bundles OPA, règles CRS, Falco et Suricata publiés dans des compartiments S3 répliqués.

### 11.5 Réplication des secrets et configurations

- AWS Secrets Manager : réplication multirégionale des secrets, rotation pilotée depuis Paris, promotion des répliques en secrets autonomes lors de la bascule.
- KMS : clés multirégionales partageant le même matériel, ce qui rend déchiffrables à Francfort les données chiffrées à Paris.
- SPIRE : domaine de confiance propre à Francfort, fédéré avec celui de Paris par échange des bundles, ce qui authentifie les flux de réplication F-19 et F-20.
- Certificats publics émis à l'avance dans chaque région par cert-manager (validation DNS-01) : aucun renouvellement n'est nécessaire au moment de la bascule.
- Keycloak : royaumes décrits par le code, base répliquée avec `pg-core`, clés de signature des jetons conservées dans Secrets Manager et répliquées avec les autres secrets (DEC-27), de sorte que les jetons en cours restent valides.
- Configuration de plateforme : dépôt Git unique avec superpositions par région ; aucune modification manuelle en reprise (NFR-MAINT-03).

### 11.6 Procédure de bascule du routage

1. Déclaration de l'incident régional, ouverture de la cellule de crise, horodatage T0 ; demande immédiate de réservations de capacité à la demande pour l'edge et Centrifugo (DEC-26).
2. Isolement de Paris : répartition du trafic Global Accelerator à 0 % pour Paris ; arrêt de MirrorMaker 2 et des réplications entrantes à Francfort, afin qu'un retour partiel de Paris ne crée pas deux régions actives ; révocation des rôles d'écriture des services de Paris s'ils sont encore joignables.
3. Kafka : les topics `msg` et `read_pointers` sont répliqués avec une politique de réplication à l'identique, qui conserve leurs noms. La borne d'horodatage (`message.timestamp.before.max.ms`), désactivée pendant la réplication puisque MirrorMaker 2 conserve les horodatages d'origine, est réactivée. Les positions des groupes de consommateurs sont traduites par les points de contrôle de MirrorMaker 2. La rétention est rétablie à 7 jours et les volumes des brokers sont étendus à chaud (DEC-28).
4. PostgreSQL : promotion du standby cluster, ajout d'un troisième membre, activation de la réplication synchrone stricte.
5. `messaging-writer` reprend le topic `msg` depuis les positions traduites et comble l'écart avec la base promue ; l'écriture est idempotente. Le filigrane de stabilité est recalculé (DEC-16). La frontière historique, répliquée avec `pg-messages`, reste valide : une partition n'est supprimée à Paris qu'après réplication confirmée de son archive à Francfort (§3.5 de [03](03-donnees-et-flux.md)). L'archivage quotidien reprend à Francfort après la bascule.
6. Application de la superposition GitOps de bascule : démarrage et extension des flottes.
7. Répartition du trafic Global Accelerator à 100 % vers Francfort. Les adresses anycast et les enregistrements DNS de l'API ne changent pas ; le TTL de 300 s ne concerne que l'activation éventuelle du chemin de repli PO-06. Les ressources statiques basculent par le groupe d'origines CloudFront (DEC-15).
8. Vérification de SLI-01, SLI-02, de la latence, du lag et des reconnexions ; levée progressive du délestage.
9. Pièces jointes non répliquées : marquées perdues, puis réémises par les terminaux émetteurs à partir de leur copie chiffrée (DEC-21).

Le retour vers Paris est une opération planifiée, engagée après resynchronisation inverse complète, jamais à chaud.

### 11.7 Tests périodiques de reprise

| Test | Fréquence | Critère de réussite |
| --- | --- | --- |
| Contrôles automatiques de préparation (NFR-RES-10) | Quotidien, revue mensuelle | Tous les indicateurs au vert |
| Restauration cloisonnée : promotion d'une copie des données de Francfort dans un environnement isolé, sans interrompre la réplication | Trimestriel | RPO mesuré ≤ 1 s pour les données transactionnelles ; cohérence du filigrane et des pointeurs |
| Bascule complète en préproduction, selon la procédure du §11.6 | Trimestriel | RTO mesuré ≤ 30 min |
| Bascule réelle de production en heure creuse, suivie d'un retour planifié | Annuel | RTO ≤ 30 min, RPO ≤ 1 s, SLO respecté hors fenêtre de bascule |
| Validation du pilot light réduit (levier A2 de [04](04-securite-mitre-finops.md), §5.6), avant son adoption puis à chaque exercice annuel | Préalable à A2, puis annuel | Démonstration de bout en bout, sur la région de reprise dimensionnée selon A2 : montée en capacité EKS (nœuds Karpenter prêts, pods planifiés) ; disponibilité de PostgreSQL (redimensionnement vertical et permutation Patroni) et de Kafka (redimensionnement des brokers, rétention rétablie) ; restauration des dépendances (Keycloak, SPIRE, ElastiCache, secrets, `sync-api` et proxys Centrifugo, lecture du stockage historique répliqué) ; réacheminement du trafic par Global Accelerator ; absorption de la charge nominale (5 000 msg/s, 150 000 connexions) pendant 1 h avec NFR-PERF-01 respectée. RTO ≤ 30 min et RPO ≤ 1 s mesurés. En cas d'échec d'un seul critère, retour au dimensionnement de S0 : les objectifs de résilience priment sur le budget |

Chaque exercice donne lieu à un compte rendu et à la mise à jour de la procédure.
