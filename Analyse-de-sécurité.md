# Analyse de sécurité

**Groupe :** 2TL2-5
**Composition du groupe :** Carlier Néo, Haulet Nicolas, Lambert Théo
**Date :** 22/05/26

### Déclaration d'usage de l'IA

Claude (Anthropic) a été utilisé pour la reformulation et l'amélioration de certains passages de ce document. Les échanges sont disponibles ici : https://claude.ai/share/eee07fe7-2336-4087-a368-20f5ebb777b1

---

## 1.  Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

<img width="1183" height="1597" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/d7a2b9f8-707b-409a-b73d-ffd5c393664f" />


### 1.2. Justification du schéma

Architecture réseau et sécurité

L'infrastructure repose sur le principe de défense en profondeur. Le reverse proxy Nginx est placé en DMZ (avec le VPS1) comme unique point d'entrée depuis Internet. Un firewall périphérique filtre le trafic entrant vers la DMZ, tandis qu'un firewall interne isole cette dernière de la zone interne. Les serveurs VPS2 (applicatif) et VPS3 (données) sont ainsi cloisonnés pour éviter toute compromission croisée. L'administration SSH est centralisée sur le VPS1, qui sert de bastion unique. Le VPS3 est quant à lui dédié exclusivement aux bases de données et services critiques (MySQL, Redis, RabbitMQ, Worker Python).

Segmentation et adressage

Le cloisonnement applique le principe du moindre privilège. La DMZ héberge le point d'entrée et le bastion, alors que la zone interne sécurise le traitement et le stockage. Pour l'adressage IP, le réseau overlay Docker Swarm utilise la plage 10.0.0.0/24 pour la communication inter-nœuds, et les conteneurs sont répartis sur des sous-réseaux distincts (172.16.x.0/24) selon leur rôle (frontend, backend, données). Cette séparation logique permet d'appliquer des règles de filtrage strictes entre les composants.

Confinement des risques

Cette architecture réduit la surface d'attaque et contient les impacts en cas d'incident. Une compromission du reverse proxy ne donne pas accès aux APIs ni aux bases de données. De même, une faille sur le VPS2 n'expose pas le contenu du VPS3. Ces différents scénarios de menaces sont détaillés dans l'analyse de risques ci-après.

### 2.3. Identification et description des flux

| # | Source | Destination | Protocole | Port | Sens | Justification |
|---|--------|-------------|-----------|------|------|---------------|
| 1 | Internet | Firewall Périphérique | TCP | 80/443 | Entrant | Trafic web public vers la DMZ |
| 2 | Firewall Périphérique | Reverse Proxy (172.16.1.2) | HTTP/HTTPS | 80/443/tcp | Entrant | Accès utilisateur vers le site (redirection HTTP → HTTPS) |
| 3 | Reverse Proxy | Firewall Interne | TCP | 8080/5000 | Bidirectionnel | Transmission des requêtes vers la zone interne |
| 4 | Firewall Interne | Frontend Nginx (172.16.2.2) | TCP | 8080 | Entrant | Affichage des pages web statiques |
| 5 | Firewall Interne | API Misc (172.16.3.2) | TCP | 5000 | Entrant | Requêtes API calculs divers |
| 6 | Firewall Interne | API Products (172.16.3.3) | TCP | 5000 | Entrant | Requêtes API gestion produits |
| 7 | Firewall Interne | API Orders (172.16.3.4) | TCP | 5000 | Entrant | Requêtes API gestion commandes |
| 8 | APIs (172.16.3.2/3/4) | MySQL (172.16.3.5) | TCP | 3306 | Sortant | Lecture/écriture base de données |
| 9 | APIs (172.16.3.2/3/4) | Redis (172.16.3.6) | TCP | 6379 | Sortant | Mise en cache des résultats |
| 10 | API Orders (172.16.3.4) | RabbitMQ (172.16.3.7) | TCP | 5672 | Sortant | Publication messages commandes |
| 11 | RabbitMQ (172.16.3.7) | Worker Python (172.16.3.8) | TCP | 5672 | Sortant | Consommation messages asynchrones |
| 12 | Admin | VPS1 (203.0.113.1) | SSH | 22/tcp | Entrant | Accès administrateur via bastion |
| 13 | VPS1 (10.0.0.1) | VPS2 (10.0.0.2) | SSH | 22/tcp | Sortant | Administration interne |
| 14 | VPS1 (10.0.0.1) | VPS3 (10.0.0.3) | SSH | 22/tcp | Sortant | Administration interne |
| 15 | Reverse Proxy (172.16.1.2) | Internet | HTTPS | 443/tcp | Sortant | Réponse chiffrée vers le client |

## 2.4 Analyse de la sécurité des flux

### Flux nécessaires (Justification)
* **Accès Public & DMZ (1-2) :** Le pare-feu périphérique (FW1) expose uniquement les ports HTTP/HTTPS (80/443) vers le Reverse Proxy logé dans le réseau isolé `docker-dmz` (172.16.1.0/24) sur l'hôte Swarm Manager (VPS1).
* **Routage Interne (3-7) :** Le pare-feu interne (FW2) filtre et distribue les requêtes de la DMZ vers la zone réseau interne : le Frontend Nginx (port 8080) et les microservices Flask (port 5000).
* **Persistance & Messages (8-11) :** Les API Flask communiquent au sein d'un sous-réseau overlay partagé (`docker-backend` via les IP 172.16.3.x) avec MySQL (3306), Redis (6379) et le broker RabbitMQ (5672).
* **Administration (12-14) :** L'accès SSH (22) externe est strictement restreint à l'hôte VPS1 (Swarm Manager). Ce dernier sert de bastion unique pour rebondir en SSH interne vers les hôtes VPS2 et VPS3.

### Moindre privilège (Surface d'attaque réduite)
* **Isolation par Réseaux Overlay :** Les conteneurs sont cloisonnés par fonctions dans des sous-réseaux étanches (`docker-dmz`, `docker-frontend`, `docker-backend`). Un conteneur de la DMZ ne peut pas initier de connexion directe avec le sous-réseau de données sans passer par le pare-feu interne (FW2).
* **Filtrage IP/Port strict (FW2) :** Le pare-feu interne segmente finement le trafic. Par exemple, le port 5000 n'est ouvert que vers les IP spécifiques des API Flask (`172.16.3.2/3/4`), empêchant toute communication illégitime vers le reste du réseau.
* **Sécurisation des Hôtes de Virtualisation :** Les ports applicatifs (3306, 6379, 5672) transitent via l'overlay Swarm et ne sont pas exposés sur les IP publiques des hôtes VPS2 et VPS3, réduisant drastiquement la surface d'attaque externe.

### Confidentialité et Intégrité
* **Chiffrement du Trafic Externe :** Chiffrement TLS (HTTPS) obligatoire à l'entrée de la DMZ pour protéger les données des utilisateurs.
* **Cloisonnement du Trafic Inter-Hôtes :** L'utilisation du réseau de superposition Swarm (Overlay) encapsule de manière isolée le trafic applicatif transitant physiquement entre VPS2 (Worker 1) et VPS3 (Worker 2).
* **Sécurité d'Administration :** L'accès SSH sur l'IP publique de VPS1 est le seul point d'entrée de maintenance, verrouillé par clé asymétrique. Les rebonds vers VPS2/VPS3 se font exclusivement via le réseau privé sous-jacent.

---

# 3. Analyse de Sécurité

## 3.1. Identification des Biens

* **Actif 1 : Base de données MySQL (Données métiers)**
  * *Importance :* Contient les données critiques de l'entreprise (produits, commandes, comptes clients). Sa compromission affecte la conformité RGPD et sa perte paralyse l'activité commerciale.
* **Actif 2 : Code source et conteneurs (API Flask & Frontend)**
  * *Importance :* Représente la propriété intellectuelle de WoodyToys. Une altération du code pourrait injecter une porte dérobée (backdoor) affectant les utilisateurs.
* **Actif 3 : Hôte Swarm Manager (VPS1) & Clés SSH**
  * *Importance :* C'est le cerveau de l'infrastructure et le bastion d'accès. S'il est corrompu, l'attaquant prend le contrôle total de l'ensemble du cluster (VPS2 et VPS3).
* **Actif 4 : File d'attente RabbitMQ (Messages de commandes)**
  * *Importance :* Assure le transit des commandes en cours. Un arrêt ou une corruption des messages bloque le traitement logistique des ventes.

---

## 3.2. Analyse de risques

| # | Bien | Vulnérabilité | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | MySQL / Redis | Exposition des ports sur l'hôte physique | Fuite de données ou injection directe depuis l'extérieur | Faible | Fort | **Moyen** | Ne pas publier les ports (3306/6379) sur les IP publiques ; utiliser exclusivement le réseau Overlay Docker. |
| 2 | API Flask | Absence de validation des entrées (input) | Injections SQL / Défaillance des microservices | Moyenne | Fort | **Élevé** | Utilisation d'un ORM (ex: SQLAlchemy) pour paramétrer les requêtes + validation stricte (Pydantic). |
| 3 | VPS1 (Manager) | Port SSH (22) exposé sans restriction IP | Attaque par force brute / Compromission du cluster | Élevée | Critique | **Élevé** | Désactiver l'authentification par mot de passe, imposer les clés SSH et restreindre l'accès à l'IP de l'admin. |
| 4 | Image Docker | Dépendances obsolètes dans le `Dockerfile` | Exploitation de failles connues (CVE) | Moyenne | Moyen | **Moyen** | Scan automatique des images (ex: Trivy ou GitHub Dependabot) avant le déploiement. |
| 5 | VPS1 (Bastion SSH) | Point d'accès unique à toute l'infrastructure | Compromission totale du cluster en cas de prise de contrôle | Faible | Critique | **Élevé** | Authentification par clé SSH uniquement, Fail2ban, restriction de l'IP source autorisée. |
| 6 | RabbitMQ | Credentials par défaut (guest/guest) | Accès non autorisé au broker / injection de messages | Élevée | Fort | **Élevé** | Désactiver le compte guest, créer un utilisateur dédié avec mot de passe fort. |

*Justification des choix :* L'impact sur la base de données est qualifié de "Fort" car une fuite de données de commandes ou de clients nuit gravement à la réputation d'une PME. La probabilité sur le SSH non restreint est "Élevée" en raison des scans automatisés constants qui ciblent le port 22 sur Internet.

---

## 3.3. Choix des contre-mesures et risques résiduels

### Sélection des contre-mesures (Budget PME)
Dans le cadre de WoodyToys, nous privilégions des solutions open-source et des bonnes pratiques de configuration qui n'engagent pas de coûts de licence :
1. **Cloisonnement natif Docker Swarm :** Utilisation des réseaux Overlays pour isoler la DB sans acheter de pare-feux matériels supplémentaires.
2. **Durcissement SSH (Hardening) :** Clés SSH uniquement, désactivation du login root et installation de `Fail2ban` (gratuit).
3. **Sauvegardes automatisées :** Script local avec export chiffré vers un stockage cloud peu coûteux (ex: AWS S3 ou équivalent).

### Risques résiduels acceptés
* **Attaque DDoS massive :** Une PME n'a pas le budget pour contrer une attaque volumétrique de grande envergure. Risque accepté car l'impact est temporaire (indisponibilité) et ne compromet pas l'intégrité des données.
* **Faille 0-day (inconnue) sur Docker/Flask :** Impossible à anticiper sans un budget de veille et d'audit permanent. Risque accepté en comptant sur la rapidité de la communauté open-source pour patcher les CVE.

---

# 4. Monitoring et maintenance

* **Outils de surveillance :** * **Prometheus & Grafana (ou Netdata) :** Pour surveiller l'état de santé des VPS (CPU, RAM, Disque) et le nombre de conteneurs Swarm actifs.
  * **cAdvisor :** Pour collecter les métriques spécifiques de chaque conteneur.
* **Processus d'alerte :** Configuration d'**Alertmanager** pour envoyer des notifications immédiates sur un canal Discord, Slack ou par email en cas de surcharge d'un VPS ou de conteneur en anomalie (`CrashLoopBackOff`).
* **Vérification des contre-mesures :** * Automatisation d'un test de restauration des sauvegardes une fois par mois.
  * Passage régulier d'un scanner de vulnérabilité (ex: Nmap ou OpenVAS) depuis l'extérieur pour valider que seuls les ports indispensables (80, 443 et 22 restreint) répondent.

---

# 5. Continuité d'Activité et Reprise (BCP / DRP)

## 5.1. Plan de Continuité d'Activité (BCP)
Docker Swarm assure la haute disponibilité applicative en mode dégradé. Si le Worker 1 (VPS2) tombe en panne, le Swarm Manager (VPS1) détecte la perte et replanifie automatiquement les conteneurs API et Frontend sur le Worker 2 (VPS3). Le trafic utilisateur continue d'être acheminé sans interruption majeure.

## 5.2. Plan de Reprise après Sinistre (DRP)

### Objectifs
* **RTO (Recovery Time Objective) :** 2 heures. 
  * *Justification :* En cas de crash total, le déploiement de l'infrastructure via un script d'automatisation (Ansible/Docker Compose) permet de remonter les 3 machines et de relancer le cluster Swarm très rapidement.
* **RPO (Recovery Point Objective) :** 24 heures. 
  * *Justification :* Une PME comme WoodyToys peut accepter de perdre au maximum les commandes de la journée en cours, les sauvegardes de la base de données étant quotidiennes (effectuées chaque nuit à 2h du matin).

### Stratégie de sauvegarde
* **Base de données :** `mysqldump` quotidien, compressé, chiffré, puis externalisé hors du fournisseur de VPS actuel.
* **Configuration :** Sauvegarde des fichiers de configuration (`nginx.conf`, `docker-compose.yml`) et des volumes persistants critiques sur un dépôt Git privé et sécurisé.

### Procédure de reprise (Cas d'une attaque / Ransomware)
En cas de compromission totale de l'application :
1. **Isolation immédiate :** Coupure des connexions réseau (via le pare-feu du fournisseur cloud) pour stopper l'attaque ou la fuite de données.
2. **Destruction de l'environnement infecté :** Réinstallation complète (remise à zéro "clean install") des systèmes d'exploitation des VPS 1, 2 et 3.
3. **Redéploiement de l'infrastructure :** Initialisation du cluster Docker Swarm et déploiement des services à l'aide des fichiers de configuration sains stockés sur Git.
4. **Restauration des données :** Réimportation de la dernière sauvegarde saine de la base de données MySQL (J-1).
5. **Post-mortem :** Analyse des logs archivés à distance pour identifier la faille d'origine et éviter toute récidive.
