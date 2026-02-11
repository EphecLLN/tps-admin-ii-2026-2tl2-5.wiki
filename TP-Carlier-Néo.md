Noms des auteurs :  Carlier Néo
Date de réalisation : 11-02-26


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Un container du nom "sweet_shtern" est apparu.c'est une instance de l'image hello-world.

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ?   - 08b39ddd2b3d9453e5e33a226f8f8b620ba8e4ee787ae155fd8d294726ec329d
2. Quel est son nom ?           - sweet_shtern
3. Quel est son état ?          -  up
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait? -hello-world 
5. Quelle commande le container a-t-il exécuté?  - ls -a
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? -oui

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? -on voit que l'image utilisé dans le container et celle présente dans docker image ls
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  -elles sont similaires
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque!  - docker rmi
 
## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus?  le -i permet d'envoyer des données au container et -t donne l'apparence d'un vrai terminal
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? - la commande bash 
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? -PID 1: bash, PID 9:/bon/sh, PID15:ps aux
4. Avec quel utilisateur êtes-vous loggé? -root
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? -il n'a pas de résolveur

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container?  -172.17.0.3
2.  Votre container a-t'il des **ports** ouverts?  -non


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. il est sur le port 80


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python