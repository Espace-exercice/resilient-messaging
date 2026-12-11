# 04 — Sécurité défensive, MITRE ATT&CK et FinOps

| Attribut | Valeur |
| --- | --- |
| Statut | Livré (prompt 4), révisé (prompt 5 : révocation des jetons temps réel, révocation d'un accès d'exploitation, cycle de vie des clés de signature, arbitrages budgétaires, coût complet d'exploitation ; prompt 6 : arbitrages définitifs, scénario S2 retenu, plafond de 15 000 € support inclus) |
| Référentiel | [CLAUDE.md](../CLAUDE.md) |
| Documents liés | [README.md](../README.md), [01 — Cadrage et NFR](01-cadrage-et-nfr.md), [02 — Architectures couplées](02-architectures-couplees.md), [03 — Données et flux](03-donnees-et-flux.md), [ADR-001](../adr/001-uuidv7-et-idempotence.md), [ADR-002](../adr/002-centrifugo-vs-custom-ws.md), [ADR-003](../adr/003-segregation-vpn-wireguard-bastion-suricata.md) |
| Identifiants introduits | `DEC-25` à `DEC-28`, `A1`, `A2`, `P1` (variantes `P1-A` à `P1-C`), `P2` (leviers d'arbitrage budgétaire), `O-IDX`, `O-KTS`, `O-HIST` (options de réduction du coût de conservation), `O-SP3` (option d'engagement à arbitrer), `S0`, `S1` (retiré), `S2` (scénarios de coût) |

Ce document consolide la défense en profondeur de la plateforme, en évalue la couverture face à six techniques MITRE ATT&CK Enterprise et chiffre le coût mensuel de l'infrastructure au regard de NFR-COST-01. Les composants, flux (`F-xx`, `FX-xx`) et décisions (`DEC-xx`) cités sont définis dans [02 — Architectures couplées](02-architectures-couplees.md) ; les hypothèses de dimensionnement (`H-xx`) dans [01 — Cadrage et NFR](01-cadrage-et-nfr.md).

## 1. Périmètre et méthode

- Sécurité : la défense en profondeur (§2) décrit les couches traversées par une requête du plan Public et par une session du plan Privé / Exploitation, et l'étanchéité entre les deux. La couverture MITRE ATT&CK (§3) suit, pour chaque technique, le vecteur appliqué à cette architecture, les contrôles préventifs, les mécanismes de détection et le délai de la réaction automatique. Le terminal BYOD lui-même reste hors du périmètre de détection serveur (risque résiduel du §3.2 de [02](02-architectures-couplees.md)).
- Arbitrages : les points ouverts PO-06 et PO-07 de [01](01-cadrage-et-nfr.md) et le défaut de conception relevé sur la signature des jetons sont tranchés au §4.
- FinOps : le modèle (§5) chiffre la production en région primaire et le pilot light de la région de reprise, à partir de prix publics AWS datés et du taux de change de référence de la BCE. Il établit le coût du socle (S0), constate son dépassement du budget et propose un scénario d'arbitrage (S1), soumis à décision par PO-08.

## 2. Défense en profondeur

### 2.1 Vue d'ensemble

```mermaid
flowchart LR
    subgraph INT["Internet"]
        TERM["Terminal BYOD<br/>clé DPoP non extractible"]
        ADM["Poste d'administration dédié<br/>certificat de terminal"]
    end

    subgraph PUB["Plan Public BYOD"]
        direction TB
        EDGE["Route 53, Global Accelerator<br/>Shield Standard L3/L4"]
        NLB["NLB<br/>TCP 443, UDP 443"]
        CIL["Cilium L4 eBPF<br/>limitation des connexions"]
        ENV["Envoy L7<br/>TLS 1.3, WAF Coraza CRS 4,<br/>limitation de débit"]
        OPA["OPA ext_authz<br/>jeton, preuve DPoP, terminal"]
        SVC["Services et Centrifugo<br/>autorisation par objet"]
        DATA[("Kafka, PostgreSQL,<br/>ElastiCache, S3")]
        EDGE --> NLB --> CIL --> ENV
        ENV -->|"décision"| OPA
        ENV -->|"mTLS SPIFFE"| SVC
        SVC -->|"mTLS, TLS natif SVID"| DATA
    end

    subgraph PRV["Plan Privé / Exploitation"]
        direction TB
        POR["Portail d'enrôlement<br/>mTLS, MFA WebAuthn"]
        WG["Passerelle WireGuard<br/>clé de pair éphémère 8 h"]
        SUR["Suricata IPS en coupure"]
        BAS["Bastion durci<br/>sessions enregistrées"]
        ADMIN["API EKS, Grafana, console Keycloak,<br/>Patroni, admin-api"]
        WG -->|"TCP 22 seul"| SUR --> BAS -->|"identité nominative"| ADMIN
    end

    subgraph CTRL["Contrôles transverses"]
        CNP["Cilium NetworkPolicies<br/>refus par défaut, par identité"]
        FAL["Falco eBPF<br/>quarantaine < 2 s"]
        WORM[("Journal d'audit<br/>S3 Object Lock")]
    end

    TERM -->|"HTTPS, HTTP/3, WSS"| EDGE
    TERM -->|"URL pré-signée 300 s"| DATA
    ADM -->|"F-26 mTLS"| ENV
    ENV -->|"nom d'hôte dédié, certificat exigé"| POR
    POR -.->|"clé éphémère"| ADM
    ADM -->|"F-27 UDP 51820"| WG
    ENV --x|"FX-03 refusé"| ADMIN
    SVC --x|"FX-06 refusé"| BAS
    CNP -.-> SVC
    FAL -.->|"étiquette quarantine"| SVC
    BAS -.->|"enregistrements, alertes"| WORM
    SUR -.->|"alertes"| WORM
```

Lecture : les flèches pleines sont les seuls chemins autorisés (§9.1 de [02](02-architectures-couplees.md)) ; les deux flèches barrées matérialisent les interdictions FX-03 et FX-06, qui rendent les deux plans étanches. Le portail d'enrôlement est servi par la chaîne edge sur un nom d'hôte qui exige un certificat client : il ne présente aucune surface applicative à un terminal BYOD.

### 2.2 Couches du plan Public

| Couche | Composant | Contrôle | Ce que la couche arrête | Référence |
| --- | --- | --- | --- | --- |
| 1. Réseau mondial | Route 53, Global Accelerator | DNSSEC ; Shield Standard sur les adresses anycast | Inondations L3/L4, usurpation DNS | DEC-03, DEC-25 |
| 2. Équilibrage L4 | NLB, Cilium (eBPF, Maglev) | Seuls TCP 443 et UDP 443 ; seau à jetons de 5 000 nouvelles connexions/s | Balayage de ports, tempêtes de connexions | NFR-SEC-05, NFR-RES-05 |
| 3. Proxy L7 | Envoy | TLS 1.3 sans 0-RTT ; validation du schéma OpenAPI ; WAF Coraza CRS 4 ; limitation de débit par adresse IP avant authentification | Injections, requêtes hors contrat, abus non authentifiés | DEC-04, NFR-SEC-12 |
| 4. Décision contextuelle | OPA adjacent à Envoy | Signature et validité du jeton, preuve DPoP et nonce, statut du terminal, portée, version du client | Jeton volé rejoué depuis un autre terminal, terminal révoqué | DEC-06, NFR-SEC-03 |
| 5. Limitation authentifiée | Service de limitation d'Envoy | Quota par terminal et plafond par utilisateur, compteurs partagés | Abus de consommation, contournement par multiplication des terminaux | DEC-24 |
| 6. Service | Microservices Node.js, Centrifugo | Autorisation par objet ; identités dérivées du jeton ; jetons temps réel de 300 s révocables | Accès à une conversation tierce (OWASP API1, API3) | DEC-06, DEC-23, §3.4 de [03](03-donnees-et-flux.md) |
| 7. Intra-cluster | SPIRE, proxys Envoy adjacents, Cilium | mTLS SPIFFE ; politique d'autorisation par identité ; refus par défaut (§2.4) | Mouvement latéral depuis un pod compromis | DEC-07, NFR-SEC-02 |
| 8. Exécution | Falco eBPF, Falco Talon | Détection noyau ; quarantaine réseau du pod | Exécution de commandes, connexions sortantes illégitimes | DEC-13, NFR-SEC-07 |
| 9. Données | KMS, MLS, Object Lock | Chiffrement au repos ; contenu chiffré de bout en bout ; journal d'audit et sauvegardes non effaçables | Lecture de contenu, destruction des preuves et des sauvegardes | NFR-SEC-04, NFR-SEC-08, DEC-14 |

### 2.3 Étanchéité entre les plans

| Invariant | Mise en œuvre | Vérification |
| --- | --- | --- |
| Aucune console, métrique ou API d'administration n'est joignable depuis le plan Public | Aucune route Envoy vers ces cibles ; politiques Cilium par identité (FX-03) ; point de terminaison de l'API EKS privé (FX-02) | Balayage externe continu (NFR-SEC-05) ; test de non-régression des routes Envoy |
| Le plan Privé n'a qu'une entrée réseau, la passerelle WireGuard | UDP 51820 seul exposé ; passerelle muette pour tout paquet non authentifié | Balayage externe continu |
| Aucune charge de travail ne peut initier une connexion vers le Bastion ou la passerelle | Groupes de sécurité et politiques Cilium (FX-06) ; la passerelle reçoit ses clés de pair par un flux qu'elle ouvre elle-même vers le portail (F-36) | Audit des flux Hubble : 0 flux entrant vers ces cibles |
| Les identités sont distinctes | Royaumes Keycloak `public` et `ops` étanches ; autorité de certification d'exploitation propre | Revue de configuration Keycloak |
| Le Bastion ne sort pas vers Internet | Groupe de sécurité sans règle sortante vers Internet ; blocage Suricata (FX-05) | Test trimestriel de sortie depuis le Bastion |

### 2.4 Cilium NetworkPolicies en refus par défaut

- Une politique de cluster refuse tout trafic entrant et sortant pour chaque espace de noms applicatif ; seuls les flux du §9.1 de [02](02-architectures-couplees.md) sont ouverts, par identité Cilium (étiquettes de compte de service), jamais par adresse IP.
- Les sorties vers Internet sont limitées par nom de domaine aux seuls flux F-17 et F-18 ; la résolution DNS passe par le proxy DNS de Cilium, qui journalise chaque requête refusée.
- La politique de quarantaine est préinstallée sur tous les espaces de noms : un pod étiqueté `quarantine=true` perd tout flux, y compris DNS.
- Hubble exporte les flux refusés vers P4. Un flux refusé entre deux identités applicatives déclenche une alerte : en régime établi, il signale une erreur de configuration ou un mouvement latéral.

Extrait de la politique de quarantaine, qui ne laisse passer aucun flux :

```yaml
spec:
  endpointSelector:
    matchLabels:
      quarantine: "true"
  ingressDeny:
    - fromEntities: ["all"]
  egressDeny:
    - toEntities: ["all"]
```

## 3. Couverture MITRE ATT&CK Enterprise

### 3.1 Synthèse

Le délai de réaction mesure l'intervalle entre l'événement détecté et l'application effective de la contre-mesure automatique. Une prévention synchrone (refus de la requête, rejet du paquet) a un délai nul au sens de la contre-mesure : l'action n'a pas lieu.

| Technique | Vecteur principal dans cette architecture | Prévention | Détection | Réaction automatique et délai |
| --- | --- | --- | --- | --- |
| T1190 Exploit Public-Facing Application | Vulnérabilité d'Envoy, de Keycloak, de Centrifugo ou d'un service Node.js atteinte par le plan Public | WAF CRS 4 et patch virtuel sous 24 h, validation du schéma, OPA avant toute route, images minimales | Journaux WAF, Falco (processus, fichiers, connexions), flux refusés Hubble | Requête refusée de façon synchrone ; quarantaine du pod en 1,5 s |
| T1528 Steal Application Access Token | Vol d'un jeton dans le navigateur, d'un jeton de rafraîchissement, d'un jeton temps réel ou d'un jeton de compte de service | DPoP à clé non extractible, jetons de 300 s, rotation des jetons de rafraîchissement, IMDSv2 | Réutilisation d'un jeton de rafraîchissement, échecs de preuve DPoP, lecture de jeton par un processus inattendu | Session révoquée à la détection ; connexions temps réel fermées en 1 s environ ; quarantaine du pod en 1,5 s |
| T1021 Remote Services | Rebond SSH avec des identifiants d'opérateur dérobés ; appel direct d'un service interne depuis un pod compromis | WireGuard à clé éphémère, MFA, certificats SSH courts, mTLS SPIFFE, refus par défaut | Signatures Suricata, enregistrement des sessions, audit Kubernetes, flux refusés | Paquets rejetés en coupure ; pair WireGuard révoqué en 5 s au plus ; quarantaine du pod en 1,5 s |
| T1059 Command and Scripting Interpreter | Interpréteur lancé dans un conteneur après exécution de code à distance ; `kubectl exec` abusif | Images sans shell, système de fichiers en lecture seule, seccomp, RBAC sans `pods/exec` | Règles Falco sur `execve` ; audit Kubernetes | Quarantaine du pod en 1,5 s |
| T1567 Exfiltration Over Web Service | Envoi de données vers un stockage en ligne ou un compartiment S3 tiers depuis un pod ou le Bastion | Sortie limitée par nom de domaine, politiques des points de terminaison VPC, Bastion sans Internet, contenu chiffré MLS | Requêtes DNS refusées, Falco (connexion sortante inattendue), Suricata | Connexion refusée de façon synchrone ; quarantaine du pod en 1,5 s ; pair WireGuard révoqué en 5 s au plus |
| T1485 Data Destruction | Suppression de partitions, de topics, d'objets ou de sauvegardes par un compte compromis | Privilèges destructeurs retirés aux identités de service, Object Lock, suppression de topics désactivée | pgaudit, CloudTrail, métriques de suppression S3 | Quarantaine du pod en 1,5 s si l'origine est une charge de travail ; sinon alerte et restauration (RPO 0 sur les données acquittées) |

### 3.2 T1190 — Exploit Public-Facing Application

| Aspect | Contenu |
| --- | --- |
| Vecteur | Requête forgée exploitant une vulnérabilité d'Envoy, du WAF, de Keycloak (chemins du royaume `public`), de Centrifugo ou d'un service Node.js (désérialisation, pollution de prototype, contournement de validation). |
| Prévention | Surface réduite aux routes du contrat OpenAPI, toute autre route est refusée (API9) ; validation du schéma à l'edge (`additionalProperties: false`, tailles bornées) ; WAF CRS 4 aligné sous 30 jours, patch virtuel sous 24 h pour une vulnérabilité critique exploitée (NFR-SEC-12) ; décision OPA avant tout service ; images distroless signées, analysées dans la chaîne d'intégration ; conteneurs non root, système de fichiers en lecture seule, profil seccomp `RuntimeDefault` ; refus par défaut Cilium, qui borne la portée d'une compromission aux flux de l'identité du pod. |
| Détection | Journaux de blocage WAF avec l'identifiant de règle ; règles Falco sur l'écriture dans un répertoire de binaires, le lancement d'un processus inattendu et les connexions sortantes hors liste ; flux refusés Hubble ; pics d'erreurs 5xx par route. |
| Réaction automatique | Requête bloquée par le WAF ou par la validation du schéma, de façon synchrone. Après une exploitation réussie, la première action détectable dans le conteneur déclenche la quarantaine du pod en 1,5 s (§3.8). |
| Risque résiduel | Vulnérabilité inconnue n'entraînant aucune action détectable par Falco (lecture en mémoire des données du processus). L'impact reste borné par MLS : un service ne détient aucun contenu en clair. |

### 3.3 T1528 — Steal Application Access Token

| Aspect | Contenu |
| --- | --- |
| Vecteur | Côté terminal : script injecté ou extension de navigateur malveillante qui lit un jeton d'accès, de rafraîchissement ou temps réel. Côté plateforme : jeton journalisé par erreur ; lecture du jeton de compte de service, du socket SPIRE ou des identifiants d'instance depuis un pod compromis. |
| Prévention | Jetons d'accès et de rafraîchissement liés par DPoP à une clé WebCrypto non extractible : un jeton exfiltré est inutilisable depuis un autre terminal (NFR-SEC-03). Jetons conservés dans la mémoire du Web Worker, jamais dans `localStorage` ; politique CSP stricte et Trusted Types. Jeton d'accès de 300 s, rotation des jetons de rafraîchissement. Jetons temps réel de 300 s, à usage unique, versionnés et vérifiés par `sync-api` à chaque établissement (DEC-23). Journaux sans jeton (NFR-PRIV-02). IMDSv2 obligatoire avec une limite de sauts de 1 ; identités de pod EKS à moindre privilège ; socket SPIRE monté dans les seuls pods qui en ont besoin. |
| Détection | Réutilisation d'un jeton de rafraîchissement déjà consommé (événement Keycloak) ; taux d'échec de preuve DPoP par utilisateur (empreinte `cnf.jkt` non concordante) ; règle Falco sur la lecture du jeton de compte de service ou du socket SPIRE par un processus autre que celui du service. |
| Réaction automatique | La réutilisation d'un jeton de rafraîchissement est refusée et `device-registry` clôt la session Keycloak du terminal à réception de l'événement ; les connexions Centrifugo du terminal sont fermées par l'API serveur en 1 s environ, et en 300 s au plus si cet appel échoue. Dans le cluster, quarantaine du pod en 1,5 s. |
| Risque résiduel | Un script exécuté dans le contexte de l'application sur un terminal compromis peut utiliser la clé DPoP sans l'extraire, tant que la session dure. Ce cas relève du risque résiduel du §3.2 de [02](02-architectures-couplees.md) ; la révocation du terminal y met fin. Un jeton temps réel volé et non encore utilisé ouvre au plus une connexion ; il est refusé dès la révocation du terminal, et la connexion ne reçoit que des contenus chiffrés, illisibles sans l'état MLS du terminal. |

### 3.4 T1021 — Remote Services

| Aspect | Contenu |
| --- | --- |
| Vecteur | Plan Privé : connexion SSH au Bastion avec un certificat et une clé WireGuard dérobés sur un poste d'administration ; rebond depuis le Bastion vers des cibles non autorisées. Plan Public : appel direct, depuis un pod compromis, d'un service interne, de Patroni, de Kafka ou de l'API d'administration de Centrifugo. |
| Prévention | Portail d'enrôlement sous mTLS et MFA WebAuthn ; clés de pair WireGuard éphémères de 8 h ; certificats SSH nominatifs de courte durée ; Bastion seul point de rebond (F-28 à F-30), comptes à privilèges temporaires. Aucun démon SSH sur les nœuds EKS. Dans le cluster : mTLS SPIFFE avec autorisation par identité (DEC-07), refus par défaut Cilium, API d'administration joignables depuis le Bastion seul (F-29). |
| Détection | Suricata en coupure : balayage latéral, tunnel SSH détourné, protocole inattendu sur un port autorisé ; enregistrement intégral des sessions ; audit Kubernetes ; flux refusés Hubble entre identités applicatives ; connexion d'exploitation hors vacation déclarée. |
| Réaction automatique | Paquets rejetés par Suricata dès la signature de haute confiance, sans délai perceptible. Révocation automatique du pair WireGuard d'origine en 5 s au plus (§3.8), qui coupe le tunnel de l'opérateur concerné. Quarantaine du pod en 1,5 s si l'origine est une charge de travail. |
| Risque résiduel | Opérateur légitime agissant de façon malveillante dans le périmètre de ses droits : traité par l'enregistrement des sessions, le journal WORM et la double validation des opérations de bris de glace, non par une réaction automatique. |

### 3.5 T1059 — Command and Scripting Interpreter

| Aspect | Contenu |
| --- | --- |
| Vecteur | Exécution d'un shell, de `node -e` ou d'un script téléchargé dans un conteneur après exploitation (T1190) ; `kubectl exec` par un compte compromis ; scripts lancés depuis le Bastion. |
| Prévention | Images distroless sans shell ni gestionnaire de paquets ; système de fichiers racine en lecture seule, volumes temporaires montés `noexec` ; Node.js lancé avec `--disallow-code-generation-from-strings` ; RBAC Kubernetes sans droit `pods/exec` hors rôle de bris de glace ; Bastion avec liste blanche de commandes par rôle. |
| Détection | Règles Falco sur `execve` : shell lancé dans un conteneur, processus hors de la liste attendue de l'image, binaire écrit puis exécuté ; audit Kubernetes sur `pods/exec` et `pods/attach` ; enregistrement des sessions du Bastion. |
| Réaction automatique | Quarantaine du pod en 1,5 s. Le pod n'est pas supprimé : sa mémoire et son système de fichiers restent disponibles pour l'analyse (DEC-13). |
| Risque résiduel | Code malveillant exécuté dans le processus Node.js lui-même, sans nouveau processus ; il reste détectable par ses effets (connexion sortante, lecture de fichiers sensibles), pas par `execve`. |

### 3.6 T1567 — Exfiltration Over Web Service

| Aspect | Contenu |
| --- | --- |
| Vecteur | Envoi de données vers un service de stockage en ligne, un site de partage ou un compartiment S3 appartenant à l'attaquant, depuis un pod compromis ou depuis le Bastion ; détournement des URL pré-signées pour héberger des données sur la plateforme. |
| Prévention | Contenus chiffrés de bout en bout (MLS) : les données exfiltrables côté serveur sont des chiffrés et des métadonnées. Sorties Internet limitées par nom de domaine à F-17 et F-18 ; politiques des points de terminaison VPC S3 limitées aux compartiments de l'organisation (condition `aws:ResourceOrgID`), ce qui interdit l'écriture vers un compartiment tiers par le réseau AWS ; Bastion sans sortie Internet (FX-05). URL pré-signées à usage unique, de 300 s, contraintes en taille et en type, quotas H-22 et H-23 ; objets non référencés purgés après 24 h. |
| Détection | Requêtes DNS refusées par le proxy DNS de Cilium ; règle Falco sur une connexion sortante vers une destination hors liste ; règles Suricata d'exfiltration sur le Bastion ; volume de sortie NAT par identité au-delà de la référence. |
| Réaction automatique | Connexion refusée de façon synchrone par Cilium ou par la politique du point de terminaison ; quarantaine du pod en 1,5 s ; révocation du pair WireGuard en 5 s au plus si l'origine est une session d'exploitation. |
| Risque résiduel | Exfiltration lente de métadonnées par un canal autorisé (notifications de réveil F-17). Les notifications ne portent aucun contenu et leur charge utile est bornée ; une dérive de volume par identité est alertée. |

### 3.7 T1485 — Data Destruction

| Aspect | Contenu |
| --- | --- |
| Vecteur | Suppression de partitions ou de tables PostgreSQL, de topics Kafka, d'objets S3, de sauvegardes ou du journal d'audit, par une identité de service compromise ou par un compte d'exploitation dérobé. La réplication synchrone propage une suppression à tous les réplicas : elle ne protège pas contre la destruction. |
| Prévention | Rôles PostgreSQL de service sans droit DDL ni `TRUNCATE` ; le détachement des partitions expirées est réservé à un rôle de maintenance distinct. Suppression de topics désactivée sur les brokers (`delete.topic.enable=false`) et listes de contrôle d'accès Kafka sans droit `Delete` pour les identités de service. Compartiments des sauvegardes pgBackRest et du journal d'audit sous Object Lock en mode conformité (14 jours pour les sauvegardes, 365 jours pour l'audit) ; compartiment des pièces jointes versionné, suppression réservée au rôle de purge de `attachments-api`, versions non courantes conservées 1 jour. Politique de contrôle de service AWS Organizations interdisant la modification des politiques de compartiment, des règles de cycle de vie et de la configuration Object Lock hors rôle de bris de glace. |
| Détection | pgaudit sur les ordres DDL et `TRUNCATE` ; alertes CloudTrail sur les appels de configuration S3, KMS (planification de suppression de clé) et Kafka ; métriques de requêtes S3 (`DeleteRequests`) au-delà du rythme de purge attendu ; chute brutale du nombre de lignes ou d'objets. |
| Réaction automatique | Si l'ordre provient d'une charge de travail, la règle Falco sur le client inattendu (`psql`, outil d'administration Kafka) déclenche la quarantaine du pod en 1,5 s. Une destruction initiée depuis le Bastion n'a pas de réaction automatique : elle déclenche une alerte d'astreinte, l'arrêt d'une session humaine sur un faux positif étant plus coûteux que le délai d'intervention. |
| Restauration | Messages acquittés : rejeu depuis Kafka (7 jours, H-11), puis restauration à un instant donné par pgBackRest. Objets : versions non courantes du jour, puis réplicas de la région de reprise. Clés KMS : délai de suppression de 30 jours, annulable. |
| Risque résiduel | Destruction simultanée de Kafka et de PostgreSQL par un compte de bris de glace : couverte par les sauvegardes sous Object Lock, avec une perte bornée à l'intervalle d'archivage des WAL. |

### 3.8 Chaîne de réaction automatisée

```mermaid
flowchart LR
    subgraph K8S["Plan Public : charges de travail"]
        FAL["Falco eBPF<br/>règle critique"]
        SID["Falcosidekick"]
        TAL["Falco Talon"]
        API["API Kubernetes<br/>étiquette quarantine=true"]
        CIL["Cilium<br/>politique de quarantaine"]
        FAL -->|"100 ms"| SID -->|"200 ms"| TAL -->|"500 ms"| API -->|"700 ms"| CIL
    end

    subgraph OPS["Plan Privé : sessions d'exploitation"]
        SUR["Suricata<br/>signature haute confiance,<br/>rejet immédiat du paquet"]
        RSP["Répondeur du Bastion"]
        BLK["Blocage local de l'adresse de tunnel,<br/>fermeture des sessions SSH"]
        POR["Portail d'enrôlement"]
        WG["Passerelles WireGuard<br/>retrait du pair"]
        SUR -->|"500 ms"| RSP -->|"200 ms"| BLK
        RSP -->|"F-37, 500 ms"| POR -->|"F-36, 1 s"| WG
    end
```

| Mécanisme | Déclencheur | Contre-mesure | Budget | Objectif |
| --- | --- | --- | --- | --- |
| Quarantaine de pod | Règle Falco de sévérité critique | Isolement réseau total du pod, conservé pour analyse | 1,5 s (§7.2 de [02](02-architectures-couplees.md)) | < 2 s (NFR-SEC-07) |
| Rejet en coupure | Signature Suricata de haute confiance | Rejet du paquet et réinitialisation de la connexion | Traitement en ligne, de l'ordre de la milliseconde | Aucun paquet transmis après la signature |
| Révocation d'un accès d'exploitation | Alerte Suricata de haute confiance sur le flux d'un pair, ou révocation décidée dans le portail | Blocage local de l'adresse de tunnel du pair sur le Bastion et fermeture de ses sessions SSH ; puis retrait de la clé du pair sur les deux passerelles | Tunnel inutilisable après 0,5 s (lecture de l'alerte) + 0,2 s (blocage local) = 0,7 s ; pair retiré des passerelles après 0,5 s + 0,5 s (appel au portail) + 1 s (diffusion) = 2 s | ≤ 5 s entre l'événement et l'impossibilité effective d'utiliser le tunnel (NFR-SEC-16) |
| Révocation de session | Réutilisation d'un jeton de rafraîchissement, révocation d'un terminal | Session Keycloak close, connexions Centrifugo fermées, anciens jetons temps réel refusés à l'établissement | Écriture de la révocation, puis 1 s au p99 par l'API serveur ; 300 s au plus à défaut (DEC-23) | NFR-SEC-15 |
| Refus synchrone | WAF, validation du schéma, OPA, limitation de débit, Cilium | Requête ou connexion refusée | Nul | — |

Le délai de révocation d'un accès d'exploitation est mesuré entre l'horodatage de l'événement (alerte Suricata ou décision enregistrée par le portail) et l'impossibilité effective d'utiliser le tunnel, constatée par l'échec sans reprise de paquets de sonde émis toutes les 100 ms dans le tunnel (NFR-SEC-16). Le blocage local sur le Bastion suffit à rendre le tunnel inutilisable, puisqu'il ne donne accès qu'au Bastion ; il ne dépend ni du portail ni des passerelles. Le retrait du pair sur les passerelles le complète. Si une passerelle perd son flux vers le portail, elle refuse tout nouvel enrôlement jusqu'à son rétablissement. Ce retrait repose sur deux flux de la matrice du §9.1 de [02](02-architectures-couplees.md) : F-36, flux ouvert par chaque passerelle vers le portail pour recevoir les clés accordées et révoquées, et F-37, appel du répondeur du Bastion au portail, limité à la révocation. Aucun flux n'est initié vers la passerelle ou le Bastion, conformément à FX-06. Le répondeur ne révoque que le pair à l'origine du flux signalé ; une révocation erronée coûte à l'opérateur un nouvel enrôlement. Toutes les réactions automatiques sont journalisées dans le journal d'audit et notifiées à l'astreinte.

## 4. Arbitrages de sécurité

### 4.1 Protection contre les attaques volumétriques applicatives (PO-06)

Global Accelerator bénéficie de Shield Standard, qui absorbe les attaques L3 et L4. Les attaques L7 (requêtes HTTP légitimes en forme, en très grand nombre) sont d'abord contenues par la chaîne Envoy : seau à jetons sur les nouvelles connexions, limitation par adresse IP avant authentification, refus par OPA des requêtes non authentifiées, délestage. Au-delà de la capacité de l'edge, une protection en amont devient nécessaire.

| Option | Coût mensuel | Délai d'activation | Limites |
| --- | --- | --- | --- |
| AWS Shield Advanced | 3 000 $, soit 2 764 €, plus 0,025 $ par Go sortant par Global Accelerator, soit 556 $ pour les 22 238 Go du modèle (§5.3) | Permanent | 18 % du budget pour la seule redevance fixe |
| Chemin de repli CloudFront et AWS WAF, pré-provisionné | 15 $ à l'arrêt (une web ACL et dix règles) ; en activité, 0,60 $ par million de requêtes, soit 45 $ par heure à 21 000 req/s (H-16), hors trafic CloudFront | ≤ 10 min | Bascule DNS ; le chemin de repli doit être testé pour rester opérationnel |
| Aucune protection supplémentaire | 0 | — | Disponibilité exposée à toute attaque L7 dépassant la capacité de l'edge |

### DEC-25 — Protection volumétrique L7 par Shield Standard et chemin de repli pré-provisionné

Décision : AWS Shield Advanced n'est pas retenu. Une distribution CloudFront protégée par AWS WAF (règles de débit, listes de réputation gérées par AWS) est pré-provisionnée devant la même origine, par une origine VPC CloudFront vers le NLB. En cas d'attaque L7 dépassant la capacité de l'edge, l'enregistrement DNS du nom d'hôte d'API bascule de Global Accelerator vers CloudFront (durée de vie DNS de 60 s), sur décision du responsable d'incident, en 10 min au plus. Le nom d'hôte ne change pas : les preuves DPoP (`htu`) restent valides et le WebSocket est relayé par CloudFront.

| Axe | Justification |
| --- | --- |
| Latence | Hors attaque, aucun saut supplémentaire. Pendant la bascule, CloudFront ajoute un saut, compensé par la terminaison TLS au point de présence ; HTTP/3 reste disponible pour les terminaux. |
| Sécurité | Filtrage L7 en amont à la capacité du réseau CloudFront ; les contrôles Envoy, OPA et DPoP restent appliqués derrière. Le délai de 10 min est couvert par le délestage (§4.4 de [02](02-architectures-couplees.md)), qui protège le chemin d'écriture pendant la décision. |
| FinOps | 15 $ par mois à l'arrêt contre 3 000 $ au moins pour Shield Advanced ; le coût d'une activation est supporté pendant l'attaque seulement. |
| Complexité d'implémentation | Distribution et web ACL décrites par le code, tenues à jour par la même chaîne que la production ; procédure de bascule et exercice semestriel à maintenir. L'origine VPC évite d'exposer le NLB à une seconde source publique. Pendant la bascule, Envoy lit l'adresse du client dans l'en-tête posé par CloudFront, auquel il ne fait confiance que depuis l'origine VPC, pour conserver la limitation par adresse IP. Le nom d'hôte du portail d'enrôlement, qui exige un certificat client, reste sur Global Accelerator. |

Alternatives écartées : Shield Advanced (coût fixe disproportionné au regard du budget, bénéfice principal, l'équipe de réponse AWS, accessible aussi par le support) ; CloudFront en permanence sur le chemin d'API (écarté par DEC-03 et DEC-15 pour la latence et l'incompatibilité avec la terminaison TLS dans Envoy).

### 4.2 Garantie de capacité en région de reprise (PO-07)

Une réservation de capacité à la demande garantit des instances dans une AZ, mais elle est facturée au tarif des instances, qu'elles tournent ou non. Pour la part critique de la bascule, soit 12 c7g.xlarge pour l'edge et 6 pour Centrifugo, le coût permanent atteint 18 × 730 h × 0,1255 $ (tarif engagé un an à Francfort) = 1 649 $, soit 1 519 € par mois, 10 % du budget.

### DEC-26 — Pas de réservation de capacité permanente en région de reprise

Décision : aucune capacité n'est réservée en permanence à Francfort. Les pools Karpenter de la région de reprise couvrent au moins six familles d'instances Graviton (c7g, c8g, c6g, m7g, m8g, m6g) dans les trois AZ ; une réservation de capacité à la demande est demandée dès la déclaration de l'incident (étape 1 du §11.6 de [02](02-architectures-couplees.md)).

| Axe | Justification |
| --- | --- |
| Latence | Sans incidence en régime nominal. |
| Sécurité | Sans incidence ; les images et configurations sont déjà répliquées (§11.4 et §11.5 de [02](02-architectures-couplees.md)). |
| FinOps | Économie de 1 519 € par mois, sans laquelle aucun scénario ne tiendrait le budget. |
| Complexité d'implémentation | Le dimensionnement doit rester valable sur plusieurs familles, ce que permet Kubernetes ; la diversité des pools est vérifiée à chaque exercice de reprise. |

Risque résiduel accepté : une pénurie simultanée de toutes les familles Graviton dans la région de reprise, lors d'une panne régionale qui ferait basculer de nombreux clients AWS. Il est revu après chaque exercice de bascule réelle (§11.7 de [02](02-architectures-couplees.md)) et, à défaut de capacité, les pools s'étendent aux familles x86 au prix d'une dépense temporaire supérieure.

### 4.3 Signature des jetons

Les §5.1 et §5.6 de [02](02-architectures-couplees.md) plaçaient initialement les clés de signature des jetons Keycloak dans KMS. Ce choix ne tient pas la charge :

- débit : au pic, 500 rafraîchissements de jetons d'accès par seconde (H-16) et 500 appels à `POST /v1/realtime/tokens`, chacun signant au moins un jeton de connexion, soit au moins 1 000 signatures par seconde, au-delà du quota de 300 signatures asymétriques ECC par seconde de KMS ;
- latence : un appel KMS par signature ajoute plusieurs millisecondes au chemin de rafraîchissement ;
- coût : à 0,15 $ par 10 000 signatures ECC, 500 signatures par seconde sur un mois de 2 626 560 s coûteraient 19 700 $, et encore 3 300 $ en tenant compte du rapport pic/moyenne de 6 (H-07).

### DEC-27 — Clés de signature des jetons hors KMS, protégées par une clé KMS

Décision : les clés ECDSA P-256 qui signent les jetons d'accès Keycloak et les jetons temps réel sont générées par une tâche de rotation dédiée et stockées dans Secrets Manager sous une clé KMS propre à cet usage. Elles sont montées en mémoire (système de fichiers `tmpfs`) par le pilote CSI Secrets Store dans les seuls pods de Keycloak, qui les charge par son fournisseur de clés à magasin de clés, et de `sync-api`, qui signe et vérifie les jetons temps réel ; aucune autre identité de pod ne peut les lire. Centrifugo ne détient aucune clé (DEC-23). KMS reste utilisé là où le débit le permet : autorité SPIRE, DNSSEC, chiffrement par enveloppe.

| Sujet | Règle |
| --- | --- |
| Identifiant `kid` | Empreinte JWK de la clé publique (RFC 7638), encodée en base64url, portée par l'en-tête de chaque jeton. Les vérificateurs (OPA pour les jetons d'accès, `sync-api` pour les jetons temps réel) choisissent la clé par son `kid`, jamais par essais successifs ; un jeton sans `kid` ou portant un `kid` inconnu est refusé. |
| Rotation planifiée | Trimestrielle, en trois étapes. Publication : la nouvelle clé publique entre dans le JWKS du royaume `public` et dans le jeu de clés de `sync-api`, sans servir à signer. Activation, 24 h plus tard : délai supérieur à la durée de cache du JWKS chez les vérificateurs, fixée à 10 min. Retrait de l'ancienne clé, 24 h après l'activation : délai supérieur à la durée de vie des jetons qu'elle a signés (300 s) augmentée de la durée de cache. |
| Coexistence | Une seule clé signe à un instant donné ; au plus deux clés vérifient. Keycloak tient la nouvelle clé à l'état actif et l'ancienne à l'état passif, utilisée en vérification seulement. |
| Jetons de rafraîchissement | Signés par Keycloak avec une clé symétrique distincte, que lui seul vérifie ; même cadence de rotation, l'ancienne clé restant en vérification pendant la durée maximale d'une session du royaume. |
| Révocation sur compromission | Activation immédiate d'une nouvelle clé, retrait de la clé compromise du JWKS et du jeu de `sync-api`, purge des caches des vérificateurs par notification. Les jetons d'accès signés par la clé compromise deviennent invalides ; les terminaux en obtiennent de nouveaux par leur jeton de rafraîchissement, signé par une autre clé. Pour les jetons temps réel, incrément de la version globale de DEC-23 : les jetons en circulation sont refusés et les connexions établies fermées à leur prochaine revalidation, en 300 s au plus. Objectif : 15 min au plus entre la décision et le retrait effectif ; exercice semestriel. |
| Synchronisation entre régions | Secrets Manager réplique les secrets à Francfort, chiffrés par une clé KMS régionale. La rotation n'est exécutée que depuis la région active et n'active une clé qu'après réplication confirmée. Un contrôle quotidien compare les `kid` publiés dans les deux régions ; tout écart alerte et bloque la rotation suivante. Après une bascule, la tâche de rotation s'exécute depuis Francfort (§11.5 de [02](02-architectures-couplees.md)). |

| Axe | Justification |
| --- | --- |
| Latence | Signature et vérification locales, de l'ordre de la dizaine de microsecondes, sans appel réseau ; sélection directe de la clé par `kid`. |
| Sécurité | La clé privée réside dans la mémoire de deux charges de travail, au lieu d'un HSM. Compensations : accès limité par identité de pod et par politique de clé KMS, lecture journalisée par CloudTrail, clé jamais écrite sur disque ni dans une base, conteneurs sans shell et en lecture seule surveillés par Falco, jetons de 300 s. La séparation des clés d'accès et de rafraîchissement permet de révoquer une clé compromise sans forcer la réauthentification des utilisateurs. |
| FinOps | Quelques secrets et une clé KMS, soit moins de 5 $ par mois, contre plusieurs milliers de dollars de signatures KMS. |
| Complexité d'implémentation | Tâche de rotation à écrire (génération, publication, activation, retrait, contrôle entre régions) ; les états actif et passif des clés sont pris en charge nativement par Keycloak ; procédure de révocation d'urgence à exercer. |

Alternatives écartées : signature dans KMS (quota, latence, coût ci-dessus) ; CloudHSM (deux HSM au moins pour la haute disponibilité, de l'ordre de 3 000 $ par mois, et une exploitation dédiée) ; clés générées et conservées dans la base de Keycloak (clé privée présente dans les sauvegardes de `pg-core`).

## 5. Modèle FinOps

### 5.1 Conventions

- Mois de 730 h et de 30,4 jours. Les incréments de pointe tournent 8 h par jour, soit 243 h par mois.
- Prix publics AWS hors taxes, en dollars, convertis au taux de référence de la BCE du 10 décembre 2026 : 1 € = 1,0855 $.
- Chaque ligne est arrondie à l'unité ; les sous-totaux et totaux sont la somme des lignes arrondies.
- Périmètre : production en région primaire (Paris, eu-west-3) et pilot light en région de reprise (Francfort, eu-central-1).
- Exclusions : environnements hors production, licences et main-d'œuvre. Le plan de support AWS ne relève pas de NFR-COST-01 : il est chiffré séparément, avec le coût complet d'exploitation (§5.10, NFR-COST-02).

### 5.2 Prix unitaires datés

Sources : fichiers de prix publics AWS publiés les 10 et 11 décembre 2026 (tarifs à la demande, Compute Savings Plans sans avance, offres réservées ElastiCache).

| Service | Unité | Paris | Francfort |
| --- | --- | ---: | ---: |
| EC2 c7g.xlarge | $ / h, à la demande / SP 1 an / SP 3 ans | 0,1717 / 0,1358 / 0,0962 | 0,1649 / 0,1255 / 0,0856 |
| EC2 m7g.medium | $ / h, à la demande / SP 1 an / SP 3 ans | 0,0476 / 0,0361 / 0,0250 | 0,0489 / 0,0373 / 0,0254 |
| EC2 m7g.large | $ / h, à la demande / SP 1 an / SP 3 ans | 0,0952 / 0,0722 / 0,0500 | 0,0978 / 0,0745 / 0,0508 |
| EC2 m7g.xlarge | $ / h, à la demande / SP 1 an / SP 3 ans | 0,1904 / 0,1444 / 0,1000 | 0,1955 / 0,1491 / 0,1017 |
| EC2 m7g.2xlarge | $ / h, à la demande / SP 1 an | 0,3808 / 0,2888 | — |
| EC2 c7g.medium | $ / h, SP 3 ans | 0,0240 | 0,0214 |
| EC2 r7g.large | $ / h, SP 3 ans | 0,0656 | 0,0674 |
| EC2 r7g.xlarge | $ / h, à la demande / SP 3 ans | 0,2516 / 0,1313 | 0,2584 / 0,1348 |
| EC2 r7g.2xlarge | $ / h, à la demande / SP 3 ans | 0,5032 / 0,2625 | 0,5168 / 0,2696 |
| EC2 x86 de référence | $ / h, à la demande : c7i.xlarge / m7i.xlarge / m7i.2xlarge / r7i.2xlarge | 0,2121 / 0,2352 / 0,4704 / 0,6216 | — |
| EKS | $ / h par cluster | 0,10 | 0,10 |
| EBS gp3 | $ / Go-mois ; $ / IOPS-mois au-delà de 3 000 ; $ / Mio/s-mois au-delà de 125 | 0,0928 ; 0,0058 ; 0,0464 | 0,0952 ; 0,0060 ; — |
| ElastiCache cache.r7g.large | $ / h, à la demande / réservé 1 an sans avance | 0,2551 / 0,1735 | — |
| ElastiCache cache.t4g.medium | $ / h, à la demande | — | 0,072 |
| S3 Standard | $ / Go-mois | 0,024 | 0,0245 |
| S3 Standard-IA | $ / Go-mois | 0,0131 | — |
| S3 requêtes | $ / 1 000 PUT ; $ / 1 000 GET | 0,0053 ; 0,00042 | 0,0054 ; — |
| S3 Replication Time Control | $ / Go | — | 0,015 |
| Sortie Internet | $ / Go, 10 premiers To ; 40 To suivants | 0,09 ; 0,085 | — |
| Transfert inter-régions | $ / Go | 0,02 | — |
| Transfert inter-AZ | $ / Go, dans chaque sens | 0,01 | — |
| Global Accelerator | $ / h ; $ / Go DT-Premium Europe | 0,025 ; 0,015 | — |
| NLB | $ / h ; $ / LCU-h | 0,02646 ; 0,0063 | 0,027 ; — |
| NAT | $ / h ; $ / Go traité | 0,05 ; 0,05 | 0,052 ; — |
| Point de terminaison VPC d'interface | $ / h | 0,011 | 0,012 |
| AWS WAF | $ / web ACL-mois ; $ / règle-mois ; $ / million de requêtes | 5 ; 1 ; 0,60 | — |
| Shield Advanced | $ / mois ; $ / Go sortant par Global Accelerator | 3 000 ; 0,025 | — |
| Secrets Manager | $ / secret-mois | 0,40 | — |
| KMS | $ / clé-mois ; $ / 10 000 signatures ECC | 1 ; 0,15 | — |

Tout réexamen du modèle reprend ces fichiers à leur date de publication la plus récente et met à jour ce tableau et la date du taux de change.

### 5.3 Hypothèses d'usage

Les volumes journaliers sont dérivés des débits de pointe du tableau 2.1 de [01](01-cadrage-et-nfr.md), multipliés par 14 400 s : c'est l'équivalence de 4 h au débit de pointe retenue par H-07.

Sortie Internet de l'API (731,5 Go par jour) :

| Flux | Calcul | Go / jour |
| --- | --- | ---: |
| Remises temps réel `NewMessage` | 72 M messages (H-07) × 4 terminaux (H-13) × 1,2 Ko (1 Ko de H-08 et l'enveloppe) | 345,6 |
| Pages de `GET /v1/sync` | 2 500 req/s × 14 400 s = 36 M pages × 5 Ko | 180,0 |
| Réponses des routes d'écriture | (5 000 + 10 000 + 2 500) req/s × 14 400 s = 252 M, majorés à 259 M pour les routes de pièces jointes et les erreurs, × 0,5 Ko | 129,5 |
| Jetons temps réel | 500 req/s × 14 400 s = 7,2 M × 4 Ko, majorant (jeton de connexion, sans jeton de souscription, DEC-23) | 28,8 |
| Rafraîchissements Keycloak | 500 req/s × 14 400 s = 7,2 M × 3 Ko | 21,6 |
| Trames `StatusUpdate` | 130 M trames de 0,2 Ko, soit 1,8 par message envoyé | 26,0 |
| Total | | 731,5 |

Autres volumes :

| Grandeur | Calcul | Valeur |
| --- | --- | ---: |
| Sortie Internet des pièces jointes | 360 Go/jour téléversés (H-17) × 2 téléchargements par pièce jointe | 720 Go/jour |
| Sortie Internet totale | (731,5 + 720) Go × 30,4 j | 44 126 Go/mois |
| Trafic facturé par Global Accelerator | 731,5 Go × 30,4 j (les pièces jointes sortent directement de S3) | 22 238 Go/mois |
| Pièces jointes stockées à Paris | 360 Go/jour × 30 jours (rétention des messages, H-09) | 10 800 Go |
| Requêtes S3 | 720 000 PUT/jour (H-17) × 30,4 j = 21,9 M ; GET = 2 × PUT = 43,8 M | — |
| Volumes Kafka par broker | 504 Go pour `msg` (H-12 / 3) + 22 500 enregistrements/s × 14 400 s × 0,2 Ko × 7 jours = 454 Go pour `read_pointers`, soit 958 Go | 1 000 Go |
| Volumes `pg-messages` par membre | 3 373 Go occupés en régime établi (31 partitions de 108 Go selon H-10, et 25 Go de tables de pointeurs, §5.6), occupation de 67,5 % | 5 000 Go |
| Sauvegardes pgBackRest | Deux sauvegardes complètes de `pg-messages` (2 × 3,24 To), archives WAL et `pg-core` | 7 500 Go |
| Ressources statiques CloudFront | 500 000 DAU (H-02) × 30,4 j × 0,24 Mo ≈ 3 584 Go, dont 1 024 Go gratuits | 2 560 Go facturés |

Transfert inter-AZ (1 100 Go par jour), sous deux conditions : consommateurs Kafka lisant le réplica de leur AZ (KIP-392) et routage préférentiel par AZ entre l'edge et les services.

| Flux | Calcul | Go / jour |
| --- | --- | ---: |
| Réplication Kafka `msg` | 72 Go × (2/3 vers le leader + 2 suiveurs) | 192 |
| Réplication Kafka `read_pointers` | 64,8 Go × 8/3 | 173 |
| Réplication synchrone PostgreSQL | 93 Go de WAL par jour avec `wal_compression=lz4` (estimation à mesurer en phase 2) × 2 réplicas | 186 |
| Moteur Redis de Centrifugo | 86,4 Go de publications × 2/3 vers Redis, puis × 2/3 × 3 nœuds abonnés en moyenne | 230 |
| Edge vers services et Centrifugo | (731,5 Go sortants + 200 Go entrants) × 1/3 hors AZ | 310 |
| Télémétrie et divers | Forfait | 9 |
| Total | | 1 100 |

Transfert inter-régions (590 Go par jour) : pièces jointes (360 Go, H-17), MirrorMaker 2 (72 + 65 Go) et WAL PostgreSQL (93 Go).

### 5.4 Ventilation mensuelle du socle S0

Le socle S0 applique les décisions actées et la politique d'engagement de DEC-28 (§5.12).

| Poste | Élément | Calcul | $ / mois | € / mois |
| --- | --- | --- | ---: | ---: |
| Calcul | Groupe de nœuds système (opérateurs, SPIRE, etcd de Patroni, KEDA, Karpenter) | 3 × m7g.xlarge × 730 h × 0,1000 $ (SP 3 ans) | 219 | 202 |
| Calcul | Edge Envoy et OPA, socle | 3 × c7g.xlarge × 730 h × 0,1358 $ (SP 1 an) | 297 | 274 |
| Calcul | Edge Envoy et OPA, incrément de pointe | 9 × c7g.xlarge × 243 h × 0,1717 $ (à la demande) | 376 | 346 |
| Calcul | Centrifugo | 6 × c7g.xlarge × 730 h × 0,1358 $ (SP 1 an) | 595 | 548 |
| Calcul | Services et consommateurs, socle | 3 × m7g.xlarge × 730 h × 0,1444 $ (SP 1 an) | 316 | 291 |
| Calcul | Services et consommateurs, incrément KEDA | 6 × m7g.2xlarge × 243 h × 0,3808 $ (à la demande) | 556 | 512 |
| Calcul | Services et consommateurs, incrément KEDA | 3 × m7g.xlarge × 243 h × 0,1904 $ (à la demande) | 139 | 128 |
| Calcul | Plan de contrôle EKS | 730 h × 0,10 $ | 73 | 67 |
| Calcul | Passerelles WireGuard | 2 × c7g.medium × 730 h × 0,0240 $ (SP 3 ans) | 35 | 32 |
| Calcul | Bastion et Suricata | 2 × m7g.large × 730 h × 0,0500 $ (SP 3 ans) | 73 | 67 |
| Calcul | Volumes racine des nœuds | 42 nœuds en moyenne × 40 Go × 0,0928 $ | 156 | 144 |
| Calcul | Sous-total | | 2 835 | 2 611 |
| Kafka | Brokers | 3 × m7g.xlarge × 730 h × 0,1000 $ (SP 3 ans) | 219 | 202 |
| Kafka | Contrôleurs KRaft | 3 × m7g.medium × 730 h × 0,0250 $ (SP 3 ans) | 55 | 50 |
| Kafka | Volumes gp3 | (3 × 1 000 Go + 3 × 20 Go) × 0,0928 $ | 284 | 262 |
| Kafka | Sous-total | | 558 | 514 |
| PostgreSQL | `pg-messages` | 3 × r7g.2xlarge × 730 h × 0,2625 $ (SP 3 ans) | 575 | 530 |
| PostgreSQL | `pg-core` | 3 × r7g.xlarge × 730 h × 0,1313 $ (SP 3 ans) | 288 | 265 |
| PostgreSQL | Volumes `pg-messages` | 3 × (5 000 Go, 9 000 IOPS et 375 Mio/s au-delà de la base) + 3 × (WAL 200 Go, 3 000 IOPS et 125 Mio/s) | 1 726 | 1 590 |
| PostgreSQL | Volumes `pg-core` et etcd | (3 × 550 Go + 3 × 20 Go) × 0,0928 $ | 159 | 146 |
| PostgreSQL | Sauvegardes pgBackRest | 7 500 Go en S3 Standard-IA × 0,0131 $ | 98 | 91 |
| PostgreSQL | Sous-total | | 2 846 | 2 622 |
| Redis | ElastiCache, 2 shards (primaire et réplica) | 4 × cache.r7g.large × 730 h × 0,1735 $ (réservé 1 an) | 507 | 467 |
| Redis | Sous-total | | 507 | 467 |
| Observabilité | ClickHouse | 2 × r7g.large × 730 h × 0,0656 $ (SP 3 ans) | 96 | 88 |
| Observabilité | Loki et passerelle OpenTelemetry | 2 × m7g.large × 730 h × 0,0500 $ (SP 3 ans) | 73 | 67 |
| Observabilité | Grafana | 1 × m7g.medium × 730 h × 0,0250 $ (SP 3 ans) | 18 | 17 |
| Observabilité | Volumes ClickHouse | 2 × 500 Go × 0,0928 $ | 93 | 85 |
| Observabilité | S3 : journaux Loki et journal d'audit WORM | (600 Go + 1 800 Go) × 0,024 $ | 58 | 53 |
| Observabilité | Sous-total | | 338 | 310 |
| S3 et egress | Pièces jointes, stockage | 10 800 Go × 0,024 $ | 259 | 239 |
| S3 et egress | Pièces jointes, requêtes | 21,9 M PUT × 0,0053 $ / 1 000 + 43,8 M GET × 0,00042 $ / 1 000 | 134 | 124 |
| S3 et egress | Sortie Internet | 44 126 Go : 10 240 Go × 0,09 $ + 33 886 Go × 0,085 $ | 3 802 | 3 502 |
| S3 et egress | Global Accelerator | 730 h × 0,025 $ + 22 238 Go × 0,015 $ (DT-Premium) | 352 | 324 |
| S3 et egress | NLB | 730 h × 0,02646 $ + 37 LCU × 730 h × 0,0063 $ | 189 | 175 |
| S3 et egress | Transfert inter-AZ | 1 100 Go/jour × 30,4 j × 0,02 $ | 669 | 616 |
| S3 et egress | NAT et points de terminaison VPC | 3 NAT × 730 h × 0,05 $ + 18 interfaces × 730 h × 0,011 $ + données | 260 | 239 |
| S3 et egress | CloudFront, ressources statiques | 2 560 Go facturés × 0,085 $ + requêtes | 238 | 219 |
| S3 et egress | Sous-total | | 5 903 | 5 438 |
| Sécurité et gouvernance | KMS | 30 clés × 1 $ + requêtes | 45 | 41 |
| Sécurité et gouvernance | Secrets Manager | 60 secrets (dont répliques) × 0,40 $ | 24 | 22 |
| Sécurité et gouvernance | Chemin de repli AWS WAF, inactif (DEC-25) | 1 web ACL × 5 $ + 10 règles × 1 $ | 15 | 14 |
| Sécurité et gouvernance | CloudTrail, AWS Config, CloudWatch, ECR, Route 53 | Forfait estimé | 250 | 230 |
| Sécurité et gouvernance | Sous-total | | 334 | 307 |
| Reprise régionale | Groupe système EKS | 3 × m7g.xlarge × 730 h × 0,1017 $ (SP 3 ans) | 223 | 205 |
| Reprise régionale | Plan de contrôle EKS | 730 h × 0,10 $ | 73 | 67 |
| Reprise régionale | Brokers Kafka | 3 × m7g.xlarge × 730 h × 0,1017 $ (SP 3 ans) | 223 | 205 |
| Reprise régionale | Standby `pg-messages` | 2 × r7g.2xlarge × 730 h × 0,2696 $ (SP 3 ans) | 394 | 363 |
| Reprise régionale | Standby `pg-core` | 2 × r7g.xlarge × 730 h × 0,1348 $ (SP 3 ans) | 197 | 181 |
| Reprise régionale | Passerelles WireGuard | 2 × c7g.medium × 730 h × 0,0214 $ (SP 3 ans) | 31 | 29 |
| Reprise régionale | Bastion | 2 × m7g.large × 730 h × 0,0508 $ (SP 3 ans) | 74 | 68 |
| Reprise régionale | ElastiCache réduit | 2 × cache.t4g.medium × 730 h × 0,072 $ | 105 | 97 |
| Reprise régionale | Volumes gp3, performances de base | 12 680 Go × 0,0952 $ | 1 207 | 1 112 |
| Reprise régionale | Réplicas S3 (pièces jointes, audit) | 12 600 Go × 0,0245 $ + 21,9 M PUT × 0,0054 $ / 1 000 | 427 | 393 |
| Reprise régionale | Réplication inter-régions | (360 + 230) Go/jour × 30,4 j × 0,02 $ + 10 944 Go × 0,015 $ (RTC) | 523 | 482 |
| Reprise régionale | NAT, points de terminaison VPC, NLB | 3 × 730 h × 0,052 $ + 18 × 730 h × 0,012 $ + 730 h × 0,027 $ | 291 | 268 |
| Reprise régionale | Sous-total | | 3 768 | 3 470 |
| Total S0 | | | 17 089 | 15 739 |

Volumes de la région de reprise : 3 brokers × 200 Go (rétention de 24 h, DEC-28) + 2 × 5 000 Go et 2 × 200 Go de WAL pour `pg-messages` + 2 × 550 Go pour `pg-core` + 3 × 20 Go pour etcd + 13 nœuds × 40 Go = 12 680 Go.

### 5.5 Démonstration : le socle dépasse le budget

| Poste | $ / mois | € / mois | Part |
| --- | ---: | ---: | ---: |
| Calcul | 2 835 | 2 611 | 16,6 % |
| Kafka | 558 | 514 | 3,3 % |
| PostgreSQL | 2 846 | 2 622 | 16,7 % |
| Redis | 507 | 467 | 3,0 % |
| Observabilité | 338 | 310 | 2,0 % |
| S3 et egress | 5 903 | 5 438 | 34,6 % |
| Sécurité et gouvernance | 334 | 307 | 2,0 % |
| Reprise régionale | 3 768 | 3 470 | 22,0 % |
| Total S0 | 17 089 | 15 739 | 100 % |

S0 = 15 739 € > 15 000 €, soit un dépassement de 739 € (4,9 %) et 0,0157 € par MAU et par mois. Le socle ne démontre donc pas NFR-COST-01. Deux postes concentrent 56,6 % de la dépense et ne relèvent pas du calcul : S3 et egress (5 438 €, dont 3 502 € de sortie Internet proportionnelle à l'usage) et la reprise régionale (3 470 €), conséquence directe du RPO régional ≤ 1 s et du RTO ≤ 30 min (DEC-02). Les leviers d'optimisation du calcul sont déjà appliqués dans S0 (§5.11) : la tenue du budget passe par des arbitrages de provisionnement et par la réduction du coût de conservation des données, soumis à décision par PO-08.

### 5.6 Arbitrages des leviers

| Levier | Arbitrage (prompts 5 et 6) | Effet retenu |
| --- | --- | --- |
| A1 | Retenu au prompt 6, sous validation des performances : occupation nominale de 69,5 % en régime établi, alerte de capacité à 70 %, extension à 75 %, seuil critique à 80 % | Volumes `pg-messages` de 4 850 Go au lieu de 5 000 Go avec 30 jours dans PostgreSQL : −70 $, soit −64 €. Avec DEC-29, la même règle donne 1 150 Go (§5.8) |
| A2 | Accepté sous condition suspensive : démonstration du RTO et du RPO régionaux par l'exercice décrit au §11.7 de [02](02-architectures-couplees.md) ; en cas d'échec, retour au dimensionnement de S0 | −408 $, soit −375 €, une fois la condition levée |
| P1 | Refusé provisoirement : la rétention serveur reste de 30 jours (H-09) tant que le responsable produit ne l'a pas explicitement validée | Aucun ; chiffrages comparatifs ci-dessous |
| P2 | Sans objet : la rétention des pièces jointes devient une politique propre de 30 jours (H-25) | Aucun |

Le scénario S1 du prompt 4 (A1 à 4 300 Go, A2 et P1, 14 332 €) est retiré.

#### A1 — Occupation des volumes de `pg-messages`

| Grandeur | Calcul | Valeur |
| --- | --- | ---: |
| Occupation en régime établi | 31 partitions (30 jours de H-09 et un jour de marge avant détachement, §3.1 de [03](03-donnees-et-flux.md)) × 108 Go (72 Go × 1,5, H-10) + 25 Go de tables de pointeurs (125 M lignes, index et marge de mise à jour compris) | 3 373 Go |
| Volume du prompt 4 | 3 373 / 4 300 | 78,4 %, au-delà du seuil nominal |
| Volume retenu | 3 373 / 0,70 = 4 819 Go, arrondi au multiple de 50 Go supérieur | 4 850 Go, soit 69,5 % |

Le volume de 4 300 Go proposé au prompt 4 omettait la partition de marge et les tables de pointeurs : il dépassait le seuil nominal de 75 % dès le régime établi. Le volume retenu place le régime établi sous l'alerte anticipée, de sorte que chaque seuil garde un sens : 70 % signale une dérive de croissance, 75 % déclenche l'extension à chaud du volume, 80 % est critique. Le gain d'A1 se réduit en conséquence à 64 € par mois.

Critères de validation, mesurés lors des tests de charge de la phase 4 de [PLAN.md](../PLAN.md) sur des volumes remplis à 75 % :

| Critère | Seuil | Méthode |
| --- | --- | --- |
| Latence | NFR-PERF-03 et NFR-PERF-05 tenues au p95 et au p99 | Test de charge à 5 000 msg/s avec synchronisations concurrentes |
| Écriture | Durée des lots de `messaging-writer` et lag Kafka identiques à ceux mesurés à 50 % d'occupation | Comparaison des deux paliers |
| Autovacuum et bloat | Partitions de messages en insertion seule, sans bloat attendu ; tables de pointeurs : bloat < 20 %, aucun retard d'autovacuum supérieur à 1 h | Métriques `pg_stat_user_tables` et estimation du bloat, alertes |
| Croissance | Extension à chaud du volume validée sous charge, sans interruption ; marge de 16 Tio par volume gp3, très au-delà du besoin | Exercice d'extension en préproduction |
| Rééquilibrage | Sans objet pour une base à primaire unique ; au-delà d'un volume, répartition des partitions sur plusieurs tablespaces | Revue de capacité trimestrielle |
| Alertes | 70 % (anticipée), 75 % (extension), 80 % (critique) ; projection de l'occupation à 30 jours | Test de déclenchement des alertes |

#### A2 — Pilot light réduit

A2 réduit en permanence les instances de Francfort (Kafka m7g.large, standby `pg-messages` r7g.xlarge, standby `pg-core` r7g.large) et les redimensionne à la bascule. Le levier n'est appliqué qu'après un exercice qui démontre, sur la région de reprise ainsi dimensionnée, la montée en capacité EKS, la disponibilité de PostgreSQL et de Kafka, la restauration des dépendances, le réacheminement du trafic et l'absorption de la charge nominale, avec un RTO ≤ 30 min et un RPO ≤ 1 s mesurés (§11.7 de [02](02-architectures-couplees.md)). L'échec d'un seul critère ramène au dimensionnement de S0 : les objectifs de résilience priment sur le budget (§3.5 de [CLAUDE.md](../CLAUDE.md)).

#### P1 — Chiffrages comparatifs de la rétention serveur

Hypothèses communes : A1 révisé appliqué (volume dimensionné pour une occupation de 70 % en régime établi), pièces jointes conservées 30 jours selon leur politique propre (H-25), journal d'audit conservé 365 jours (PO-04), politique de sauvegarde inchangée (deux sauvegardes complètes et les archives WAL), dont le volume suit la taille de la base. Volumes de sauvegarde : 2 × jours × 108 Go + 1 020 Go d'archives WAL et de `pg-core`.

| Variante | Rétention | Volume `pg-messages` par membre | Sauvegardes | $ / mois | € / mois | Écart au budget |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| P1-A | 21 jours | 3 450 Go | 5 556 Go | 16 338 | 15 046 | +46 € (+0,3 %) |
| P1-B | 30 jours | 4 850 Go | 7 500 Go | 17 019 | 15 675 | +675 € (+4,5 %) |
| P1-C | 45 jours | 7 150 Go | 10 740 Go | 18 140 | 16 707 | +1 707 € (+11,4 %) |

Une semaine de rétention coûte environ 490 € par mois (écart entre P1-A et P1-B, ramené à 7 jours). P1-A ne suffit pas seul à tenir le budget. Si le responsable produit valide ultérieurement une réduction, sa mise en œuvre exige au préalable : la compatibilité avec les obligations légales et contractuelles de conservation ; une information claire des utilisateurs sur le délai au-delà duquel un terminal hors ligne ne récupère plus ses messages ; le maintien des politiques propres des pièces jointes (H-25), des sauvegardes et du journal d'audit.

### 5.7 Réduire le coût de conservation plutôt que la durée

La consultation des conversations se fait depuis IndexedDB (offline-first, NFR-PERF-07), et un nouveau terminal ne reçoit que les messages postérieurs à son ajout au groupe MLS (§3.4 de [03](03-donnees-et-flux.md)). Le serveur ne sert donc l'historique qu'au rattrapage d'un terminal resté hors ligne. C'est ce qui rend possible une hiérarchie de stockage : stockage actif dans PostgreSQL pour les jours récents, stockage historique moins coûteux pour les jours anciens, stockage des pièces jointes avec sa propre politique.

Effets mesurés par rapport à P1-B (15 675 €), chacun isolément :

| Option | Contenu | Effet en $ / mois | Effet en € / mois | Effet sur la latence | Conditions |
| --- | --- | ---: | ---: | --- | --- |
| O-IDX | Index de déduplication (`sender_device_id`, `client_msg_id`) limité aux partitions du jour et de la veille, seules interrogées par DEC-18 ; facteur d'index estimé ramené de 1,5 à 1,33 | −267 | −247 | Aucun : la synchronisation utilise l'index (`conversation_id`, `msg_id`) | Index défini par partition et non sur la table parente ; facteur réel mesuré en phase 4 de [PLAN.md](../PLAN.md) (L4.4) |
| O-KTS | Stockage hiérarchisé de Kafka (KIP-405) : 24 h sur les volumes des brokers, les 6 jours suivants sur S3 ; rétention totale de 7 jours inchangée (H-11) | −203 | −188 | Aucun pour les consommateurs à jour ; un rejeu au-delà de 24 h lit S3, avec un débit inférieur | Version de Kafka où le stockage hiérarchisé est en disponibilité générale ; greffon de stockage distant libre ; topics en suppression, sans compactage ; test de reconstruction de PostgreSQL depuis S3 |
| O-HIST | Stockage historique : PostgreSQL conserve 7 jours ; les jours 8 à 30 sont exportés sur S3 en objets journaliers, groupés par hachage de `conversation_id` avec un index interne, soit 1 725 Go (75 Go par jour × 23 jours) répliqués à Francfort | −1 595 | −1 470 | Rattrapage au-delà de 7 jours servi par lectures partielles d'objets S3 : p99 visé < 500 ms par page, au lieu de 100 ms (NFR-PERF-05) | Exemption de NFR-PERF-05 limitée aux curseurs de plus de 7 jours, arbitrée au prompt 6 (NFR-PERF-09) ; seuls des messages stables sont exportés, ce qui ne touche pas au filigrane ; une partition n'est détachée qu'après réplication confirmée de son export à Francfort ; autorisation par objet inchangée (§3.4 de [03](03-donnees-et-flux.md)) ; suppression à 30 jours par règle de cycle de vie |
| Compression | Le chiffré MLS est pseudo-aléatoire, donc incompressible ; le gain se limite au WAL (`wal_compression`, déjà retenu au §5.3) et aux métadonnées | 0 | 0 | — | — |
| Pièces jointes en Standard-IA à J+7 | Économie de stockage de 55 $ contre environ 219 $ de transitions (21,9 M objets par mois, au tarif des requêtes Standard-IA, de l'ordre de 0,01 $ par 1 000, relevé à Francfort) ; Intelligent-Tiering n'agit qu'après 30 jours sans accès, soit au-delà de H-25 | +164 | +151 | — | Non retenu |

O-HIST est le seul levier dont l'ordre de grandeur remplace une réduction de la rétention : il économise trois fois ce que rapporterait P1-A, sans toucher au service rendu, au prix d'une latence de rattrapage plus élevée pour les terminaux hors ligne depuis plus de 7 jours. C'est un changement d'architecture, retenu au prompt 6 : il est intégré par DEC-29 (§3.5 de [03](03-donnees-et-flux.md)), qui révise DEC-17 et DEC-22 et ajoute le composant `history-archiver`, avec l'exemption de NFR-PERF-05 limitée aux curseurs de plus de 7 jours (NFR-PERF-09).

### 5.8 Scénario S2 retenu

| Scénario | Contenu | $ / mois | € / mois | € / MAU / mois | Écart au budget |
| --- | --- | ---: | ---: | ---: | ---: |
| S0 | Socle | 17 089 | 15 739 | 0,0157 | +739 € (+4,9 %) |
| P1-B | S0 + A1 révisé | 17 019 | 15 675 | 0,0157 | +675 € (+4,5 %) |
| P1-B + A2 | Après levée de la condition d'A2 | 16 611 | 15 300 | 0,0153 | +300 € (+2,0 %) |
| S2a | P1-B + A2 + O-IDX + O-KTS | 16 141 | 14 865 | 0,0149 | −135 € (−0,9 %) |
| S2 | S2a + O-HIST | 14 740 | 13 576 | 0,0136 | −1 424 € (−9,5 %) |
| S2 sans A2 | Si l'exercice d'A2 échoue | 15 148 | 13 951 | 0,0140 | −1 049 € (−7,0 %) |

Les effets ne s'additionnent pas : O-IDX agit sur un volume PostgreSQL réduit par O-HIST. Chaque ligne est calculée par le modèle complet.

Ventilation de S2 :

| Poste | $ / mois | € / mois | Variation par rapport à S0 |
| --- | ---: | ---: | ---: |
| Calcul | 2 835 | 2 611 | 0 |
| Kafka | 355 | 326 | −188 € |
| PostgreSQL | 1 707 | 1 573 | −1 049 € |
| Redis | 507 | 467 | 0 |
| Observabilité | 338 | 310 | 0 |
| S3 et egress | 5 949 | 5 481 | +43 € |
| Sécurité et gouvernance | 334 | 307 | 0 |
| Reprise régionale | 2 715 | 2 501 | −969 € |
| Total S2 | 14 740 | 13 576 | −2 163 € |

Lignes modifiées par rapport au §5.4 :

| Poste | Élément | Calcul | $ / mois | € / mois |
| --- | --- | --- | ---: | ---: |
| Kafka | Volumes gp3 | (3 × 200 Go + 3 × 20 Go) × 0,0928 $ | 61 | 56 |
| Kafka | Segments hiérarchisés sur S3 | 822 Go ((72 + 65) Go × 6 jours) × 0,024 $ | 20 | 18 |
| PostgreSQL | Volumes `pg-messages` | 3 × (1 150 Go, 9 000 IOPS et 375 Mio/s au-delà de la base) + 3 × (WAL 200 Go, 3 000 IOPS et 125 Mio/s) | 654 | 603 |
| PostgreSQL | Sauvegardes pgBackRest | 2 364 Go (2 × 7 × 96 Go + 1 020 Go) × 0,0131 $ | 31 | 29 |
| S3 et egress | Stockage historique des messages | 1 725 Go × 0,024 $ + requêtes | 46 | 43 |
| Reprise régionale | Brokers Kafka (A2) | 3 × m7g.large × 730 h × 0,0508 $ (SP 3 ans) | 111 | 102 |
| Reprise régionale | Standby `pg-messages` (A2) | 2 × r7g.xlarge × 730 h × 0,1348 $ (SP 3 ans) | 197 | 181 |
| Reprise régionale | Standby `pg-core` (A2) | 2 × r7g.large × 730 h × 0,0674 $ (SP 3 ans) | 98 | 91 |
| Reprise régionale | Volumes gp3 | 4 980 Go × 0,0952 $ | 474 | 437 |
| Reprise régionale | Stockage historique, réplica | 1 725 Go × 0,0245 $ + 75 Go/jour × 30,4 j × 0,02 $ | 88 | 81 |

Le volume `pg-messages` de S2 suit la règle d'A1 : 8 partitions × 96 Go (72 Go × 1,33) + 25 Go = 793 Go, soit 69 % de 1 150 Go.

Démonstration : S2 = 2 611 + 326 + 1 573 + 467 + 310 + 5 481 + 307 + 2 501 = 13 576 € < 15 000 €, soit 0,0136 € par MAU et par mois < 0,015 €. La marge est de 1 424 € ; elle reste de 1 049 € si l'exercice d'A2 échoue.

S2 est retenu au prompt 6 (PO-08). O-HIST est acquis (DEC-29). Conditions restantes : levée de la condition suspensive d'A2 ; mesure du facteur d'index pour O-IDX ; disponibilité générale du stockage hiérarchisé de Kafka pour O-KTS. Sans O-HIST, le budget d'infrastructure ne serait tenu qu'à 0,9 % près (S2a).

### 5.9 Sensibilité de S2

| Variation | Effet sur S2 | S2 résultant | Budget tenu |
| --- | ---: | ---: | --- |
| Taux de change à la parité (1 € = 1 $) | +1 164 € | 14 740 € | Oui |
| Taux de change d'équilibre | — | 15 000 € à 1 € = 0,9827 $ | Limite |
| Trafic +20 % (messages, sortie, inter-AZ, incréments KEDA) | +1 086 € | 14 662 € | Oui |
| Trois téléchargements par pièce jointe au lieu de deux | +857 € | 14 433 € | Oui |
| Échec de l'exercice d'A2 | +375 € | 13 951 € | Oui |
| O-HIST non validé, retour à 30 jours dans PostgreSQL (S2a) | +1 289 € | 14 865 € | Oui, à 0,9 % près |
| O-HIST non validé et trafic +20 % | +2 375 € | 15 951 € | Non |

La sortie Internet reste le premier facteur de risque : elle croît linéairement avec l'usage et n'est pas couverte par les engagements. La marge de S2 sur le plafond d'infrastructure absorbe une croissance de trafic d'environ 26 % (1 424 € rapportés aux 1 086 € de +20 %). Ce tableau porte sur NFR-COST-01 ; sur le plafond support inclus de NFR-COST-02, la marge n'est que de 197 € (§5.10) et aucune de ces variations n'est absorbée.

### 5.10 Coût complet d'exploitation

NFR-COST-01 ne couvre que les services d'infrastructure AWS de production et de reprise. Le coût complet d'exploitation y ajoute le support nécessaire à l'exploitation de la plateforme ; il est suivi séparément (NFR-COST-02).

| Rubrique | S0 | S2 | S2 sans A2 |
| --- | ---: | ---: | ---: |
| Infrastructure (NFR-COST-01) | 15 739 € | 13 576 € | 13 951 € |
| Plan de support AWS Business | 1 378 € (1 496 $) | 1 227 € (1 332 $) | 1 253 € (1 360 $) |
| Coût complet chiffré | 17 117 € | 14 803 € | 15 204 € |
| Coût complet par MAU et par mois | 0,0171 € | 0,0148 € | 0,0152 € |

Le prompt 6 plafonne le coût complet à moins de 15 000 € par mois, support inclus (NFR-COST-02, budget mensuel total du §4 de [CLAUDE.md](../CLAUDE.md)), en plus du plafond d'infrastructure de NFR-COST-01. Ce plafond est le plus contraignant. Tenue selon les conditions de S2, chaque ligne étant recalculée par le modèle complet :

| Variante | Infrastructure | Support | Coût complet | Écart au plafond |
| --- | ---: | ---: | ---: | ---: |
| S2, toutes conditions levées | 13 576 € | 1 227 € | 14 803 € | −197 € (−1,3 %) |
| S2 sans O-IDX (facteur d'index mesuré à 1,5) | 13 642 € | 1 232 € | 14 874 € | −126 € |
| S2 sans O-KTS (stockage hiérarchisé indisponible) | 13 764 € | 1 240 € | 15 004 € | +4 € |
| S2 sans O-IDX ni O-KTS | 13 830 € | 1 245 € | 15 075 € | +75 € |
| S2 sans A2 (échec de l'exercice) | 13 951 € | 1 253 € | 15 204 € | +204 € |
| S2 sans A2, sans O-IDX ni O-KTS | 14 205 € | 1 271 € | 15 476 € | +476 € |

Après O-HIST, O-IDX ne rapporte plus que 66 € d'infrastructure par mois, l'index de déduplication ne portant plus que sur 8 partitions. Le plafond support inclus n'est donc tenu que si toutes les conditions de S2 sont levées, avec une marge de 197 €, inférieure à chacun des risques du §5.9 (taux de change, trafic). Il n'est pas tenu si l'exercice d'A2 échoue ; dans ce cas, les objectifs de résilience priment (§3.5 de [CLAUDE.md](../CLAUDE.md)) et le dépassement est porté à l'arbitrage (PO-09).

Option à arbitrer, non retenue : **O-SP3**, engagement de 3 ans (Compute Savings Plan sans avance) sur les planchers de l'edge (3 c7g.xlarge), de Centrifugo (6 c7g.xlarge) et des services (3 m7g.xlarge), aujourd'hui engagés sur 1 an (DEC-28). Effet : 9 × 730 h × (0,1358 − 0,0962) $ + 3 × 730 h × (0,1444 − 0,1000) $ = 357 $, soit −329 € d'infrastructure et −23 € de support. Coûts complets avec O-SP3 : S2 14 451 € ; S2 sans A2 14 852 € ; S2 sans A2, sans O-IDX ni O-KTS 15 124 €. DEC-28 écartait cet engagement tant que les planchers n'étaient pas validés par les tests de charge ; ils le sont à l'issue de la phase 4 de [PLAN.md](../PLAN.md), qui porte la décision. Le risque est celui de DEC-28 : une dépense engagée pour 3 ans si la plateforme est arrêtée ou si les planchers baissent.

Le support Business est calculé sur la grille publique du palier (10 % des 10 000 premiers dollars de dépense mensuelle, 7 % de 10 000 à 80 000 $). Cette grille n'est pas issue des fichiers de prix du §5.2. Sa confirmation est une dépendance financière à lever avant la validation du budget de production : le coût complet de S2 et de S2 sans A2 est alors recalculé sur le tarif souscrit (PO-09, [PLAN.md](../PLAN.md)). Ce palier est le minimum compatible avec une exploitation 24 h sur 24 (support technique permanent, délai de réponse d'une heure pour un système de production en panne). Postes du coût complet non chiffrés ici : outillage d'astreinte et de gestion des incidents, environnements hors production, main-d'œuvre d'exploitation.

### 5.11 Effet des leviers structurels

Ces leviers sont déjà intégrés à S0. Chaque effet est calculé par rapport à un contre-modèle qui en est privé, toutes choses égales par ailleurs.

| Levier | Contre-modèle | Économie mensuelle |
| --- | --- | ---: |
| Nœuds ARM64 Graviton | Même parc en x86 (c7i, m7i, r7i) : coût à la demande supérieur de 19,0 %, appliqué après engagements | 852 € |
| Autoscaling KEDA sur le lag Kafka | Incréments de l'edge et des services provisionnés en permanence pour la pointe, sous Savings Plan d'un an : 9 c7g.xlarge (892 $ au lieu de 376 $), 6 m7g.2xlarge et 3 m7g.xlarge (1 581 $ au lieu de 695 $) | 1 402 $, soit 1 292 € |
| Persistance PostgreSQL par lots | Insertion message par message à 5 000 transactions/s en réplication synchrone : `pg-messages` en r7g.4xlarge (3 × 730 h × (0,5251 − 0,2625) $ = 575 $) et 7 000 IOPS de WAL de plus par membre (3 × 7 000 × 0,0058 $ = 122 $) | 697 $, soit 642 € |
| Pièces jointes par URL pré-signées | Octets relayés par l'edge et les services : DT-Premium Global Accelerator (328,5 $), LCU du NLB (211,5 $), 3 nœuds edge (297,4 $), 3 nœuds de services (316,2 $), transfert inter-AZ (447,8 $) | 1 601 $, soit 1 475 € |
| Engagements (DEC-28) | Mêmes nœuds à la demande ; ElastiCache à la demande | 2 659 € sur les nœuds, 220 € sur ElastiCache |

La somme de ces effets, calculés séparément, atteint 7 140 € par mois. Ils sont nécessaires, mais ne suffisent pas, puisque S0 reste au-dessus du budget.

### 5.12 Politique d'engagement

### DEC-28 — Politique d'engagement et d'optimisation du socle d'infrastructure

Décision : la capacité stable est couverte par des engagements dimensionnés sur son plancher, la capacité variable reste à la demande, et chaque composant adopte la configuration la moins coûteuse compatible avec ses objectifs de résilience.

| Capacité | Engagement | Justification |
| --- | --- | --- |
| Données, système, exploitation, observabilité, pilot light | Compute Savings Plan 3 ans sans avance | Taille stable, liée aux volumes de données et non à la charge horaire |
| Planchers de l'edge (3 c7g.xlarge), des services (3 m7g.xlarge) et de Centrifugo (6 c7g.xlarge) | Compute Savings Plan 1 an sans avance | Plancher garanti par la tenue d'une perte d'AZ ; le terme d'un an préserve la latitude de redimensionnement après les tests de charge |
| Incréments KEDA de l'edge et des services | À la demande | 243 h par mois : un engagement coûterait davantage que l'usage réel |
| ElastiCache | Nœuds réservés 1 an sans avance | Flotte fixe de 4 nœuds |
| Kafka de la région de reprise | Rétention de 24 h et volumes de 200 Go ; retour à 7 jours (H-11) et extension à chaud à la bascule | Le standby PostgreSQL de Francfort n'a qu'un retard inférieur à la seconde : 24 h suffisent au rejeu |
| Stockage S3 de la région de reprise | Standard, non Standard-IA | À Francfort, le prix des PUT en Standard-IA (0,01 $ / 1 000) annule le gain de stockage pour des objets répliqués en continu |

| Axe | Justification |
| --- | --- |
| Latence | Sans incidence : les engagements portent sur la facturation, non sur les instances. Les incréments restent disponibles à la demande pour KEDA. |
| Sécurité | Sans incidence. |
| FinOps | 2 879 € par mois d'économie par rapport à la demande (§5.11). Le Compute Savings Plan s'applique à toutes les familles et tailles d'instances d'une région : il ne fige pas le choix d'instance. |
| Complexité d'implémentation | Un engagement de 3 ans engage la dépense si la plateforme est arrêtée ou migre ; ce risque est accepté pour la seule capacité de données, que tout scénario de poursuite conserve. Revue trimestrielle de la couverture et du taux d'utilisation des engagements. |

Alternatives écartées : Savings Plan 3 ans sur l'ensemble du parc (planchers non encore validés par les tests de charge) ; instances Spot pour les incréments KEDA (interruptions pendant les pointes, au moment où la capacité est nécessaire ; à réexaminer pour les consommateurs non critiques après la phase 4 de [PLAN.md](../PLAN.md)).

### 5.13 Gouvernance des coûts

| Mécanisme | Mise en œuvre | Seuil |
| --- | --- | --- |
| Attribution | Étiquettes obligatoires par contexte (`BC-xx`), par plan (P1 à P4) et par environnement, imposées par politique d'étiquetage AWS Organizations | 100 % des ressources étiquetées |
| Suivi | Rapport mensuel AWS Cost Explorer par étiquette ; indicateur de coût par MAU | Écart au modèle > 5 % sur un poste : analyse |
| Alerte | AWS Budgets sur le coût complet mensuel, support inclus ; détection d'anomalies de coût par service | Alerte à 80 % et 100 % du plafond de 15 000 € |
| Engagements | Revue trimestrielle de la couverture et de l'utilisation des Savings Plans et réservations | Utilisation < 95 % : redimensionnement |
| Recalage | Mise à jour du modèle après les tests de charge (phase 4 de [PLAN.md](../PLAN.md)) et à la souscription du support, puis à chaque révision des prix publics | Écart du coût par MAU > 0,001 € : mise à jour de ce document |

## 6. Index

| Identifiant | Objet | Section |
| --- | --- | --- |
| DEC-25 | Protection volumétrique L7 par Shield Standard et chemin de repli pré-provisionné | §4.1 |
| DEC-26 | Pas de réservation de capacité permanente en région de reprise | §4.2 |
| DEC-27 | Clés de signature des jetons hors KMS, protégées par une clé KMS | §4.3 |
| DEC-28 | Politique d'engagement et d'optimisation du socle d'infrastructure | §5.12 |
| A1, A2, P1 (P1-A à P1-C), P2 | Leviers d'arbitrage budgétaire | §5.6 |
| O-IDX, O-KTS, O-HIST | Options de réduction du coût de conservation | §5.7 |
| O-SP3 | Option d'engagement de 3 ans sur les planchers, à arbitrer | §5.10 |
| S0, S2 | Scénarios de coût (S1, retiré au prompt 5) | §5.4, §5.8 |
| F-36, F-37 | Flux de révocation automatique des pairs WireGuard | §3.8 et §9.1 de [02](02-architectures-couplees.md) |
