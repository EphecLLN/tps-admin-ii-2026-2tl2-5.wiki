# Analyse de sécurité

**Groupe :** 2TL2-5
**Composition du groupe :** Carlier Néo, Haulet Nicolas, Lambert Théo
**Date :** 22/05/26

### Déclaration d'usage de l'IA

Important : Décrivez ici précisément l'usage que vous avez fait d'outils IA (nom de l'outil et type d'usage).  Si un outil a été utilisé pour généré du texte, ce texte doit être explicitement identifié, et le prompt/conversation doit être référencé (ex : lien vers une page wiki contentant les échénages avec le chatbot).

---

## 1.  Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

*Insérez ici votre schéma réseau clair et complet. Le schéma doit utiliser les conventions habituelles et identifier :*

- *Les couches hôtes et les couches conteneurisées.*
- *Les services et les liens réseaux*.
- *La segmentation en zone et les éventuels devices intermédiaires (FW)*.
- *Les liens réseaux ad-hoc.*
- *Les adresses IP et les ports.  Pour ces derniers, représentez également ceux qui sont publiés sur l'Internet.  

### 1.2. Justification du schéma

Architecture réseau et sécurité

L'infrastructure repose sur le principe de défense en profondeur. Le reverse proxy Nginx est placé en DMZ (avec le VPS1) comme unique point d'entrée depuis Internet. Un firewall périphérique filtre le trafic entrant vers la DMZ, tandis qu'un firewall interne isole cette dernière de la zone interne. Les serveurs VPS2 (applicatif) et VPS3 (données) sont ainsi cloisonnés pour éviter toute compromission croisée. L'administration SSH est centralisée sur le VPS1, qui sert de bastion unique. Le VPS3 est quant à lui dédié exclusivement aux bases de données et services critiques (MySQL, Redis, RabbitMQ, Worker Python).

Segmentation et adressage

Le cloisonnement applique le principe du moindre privilège. La DMZ héberge le point d'entrée et le bastion, alors que la zone interne sécurise le traitement et le stockage. Pour l'adressage IP, le réseau overlay Docker Swarm utilise la plage 10.0.0.0/24 pour la communication inter-nœuds, et les conteneurs sont répartis sur des sous-réseaux distincts (172.16.x.0/24) selon leur rôle (frontend, backend, données). Cette séparation logique permet d'appliquer des règles de filtrage strictes entre les composants.

Confinement des risques

Cette architecture réduit la surface d'attaque et contient les impacts en cas d'incident. Une compromission du reverse proxy ne donne pas accès aux APIs ni aux bases de données. De même, une faille sur le VPS2 n'expose pas le contenu du VPS3. Ces différents scénarios de menaces sont détaillés dans l'analyse de risques ci-après.

### 2.3. Identification et description des flux

*Listez et décrivez tous les flux de données qui circulent dans l'architecture. Vous pouvez pour cela utiliser un tableau tel que celui ci-dessous.  
Une représentation des flux sous forme de flèches par dessus le schéma réseau est également nécessaire.*  

| Source           | Destination          | Protocole | Port     | Sens            | Justification            |
| :--------------- | :------------------- | :-------- | :------- | :-------------- | :----------------------- |
| [Ex: Client Web] | [DMZ - Web Server]   | HTTPS     | 443/tcp  | Entrant         | Accès utilisateur public |
| [Ex: Web Server] | [Zone Interne - App] | TCP       | 8080/tcp | Entrant/Sortant | Communication API        |
| ...              | ...                  | ...       | ...      | ...             | ...                      |

### 2.4. Analyse  des Flux

*Analysez ces flux sous l'angle de la sécurité.*

- *Quels flux sont nécessaires et pourquoi ?*
- *Quels flux ont été bloqués ou restreints pour réduire la surface d'attaque (principe du moindre privilège) ?*
- *Comment assurez-vous l'intégrité et la confidentialité de ces flux ?*

---

## 3. Analyse de Sécurité

### 3.1. Identification des Biens

*Listez les actifs critiques de l'infrastructure WoodyToys (serveurs, bases de données, données utilisateurs, code source, etc.), et expliquez brièvement en quoi ils sont importants à protéger*

- **Actif 1 :** [Nom/Description]
- **Actif 2 :** [Nom/Description]
- ...

### 3.2. Analyse de risques

*Pour chaque bien identifié, listez les vulnérabilités techniques et les menaces associées.  Evaluez ensuite le risque associé et proposez des contre-mesures adéquates.  Pour cela, complétez le tableau. N'hésitez pas à justifier vos choix en complément du tableau*.

| #   | Bien            | Vulnérabilité                             | Menace                    | Probabilité | Impact                                         | Estimation du risque | Contre-mesure                                                 |
| --- | --------------- | ----------------------------------------- | ------------------------- | ----------- | ---------------------------------------------- | -------------------- | ------------------------------------------------------------- |
| 1   | Base de données | Défaillance du système de stockage        | Perte de données          | Moyenne     | Fort                                           | Elevé                | Backup hors site                                              |
| 2   | Base de données | Entrées utilisateurs non validées         | Injections SQL            | Moyen       | Faible (pas d'information critique dans la DB) | Moyen                | Sécurisation des champs d'input                               |
| 3   | Serveur         | Accès non limité depuis le réseau interne | Intrusion dans le système | moyenne     | Fort                                           | Elevé                | Sécurisation des accès administrateur et ségrégation en VLANs |

### 3.3.  Choix des contre-mesures et risques résiduels

**Sélection des contre-mesures :**
*Sur base de vos risques priorisés et en tenant compte d'un budget limité (PME), choisissez, parmi les contre-mesures, celles qu'il est raisonnable de mettre en place.  

**Risques résiduels  :**
*Quels sont les risques qui ne seront pas couvert par des contre-mesures?  En quoi est-ce acceptable?

---

## 4. Monitoring et maintenance

*Quels outils et processus seront utilisés pour surveiller l'infrastructure ? Comment être prévenus en cas de problème? Comment s'assurer que les contre-mesures sont toujours fonctionnelles ?*

---

## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

*Comment l'entreprise maintient-elle ses opérations en cas de perturbations ?*

### 5.2. Plan de Reprise après Sinistre (DRP)

*Comment restaurer l'application et les données après un incident majeur ?*

- **Objectifs :**
  - **RTO (Recovery Time Objective) : *valeur + justification*
  - **RPO (Recovery Point Objective) : *valeur + justification*
- **Stratégie de sauvegarde :**
- **Procédure de reprise :** *Décrivez ce que vous feriez concrètement si l'application utilisée dans les TPs est victime d'une attaque.  Comment rétablir le service?*
