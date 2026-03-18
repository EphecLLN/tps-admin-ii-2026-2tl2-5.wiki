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



# TP3 : Sécurisation des VPS

Noms des auteurs :  Carlier Néo
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

- sudo adduser "nom_user" 
- sudo usermod -aG "nom_group" "nom_user"
- groups "nom_user"  (voir les groups du user)

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation
- [ ] Modifier le port d'écoute SSH par défaut.  
- [ ] Créer un utilisateur avec des droits restreints
- [ ] Désactiver l'accès SSH de l'utilisateur ```root```
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 
# # TP4 : Mise en place et sécurisation du DNS public

# Supprimer le conteneur conflictuel : docker rm -f dns
Créer docker : docker run -d \
  --name=dns \
  -p 8053:53/udp \
  -p 8053:53/tcp \
  internetsystemsconsortium/bind9:9.18

si port deja utiliser: depuis utilisateur root : sudo systemctl disable --now systemd-resolved
sudo rm /etc/resolv.conf
# On crée un nouveau fichier avec un DNS public (Google ou Cloudflare)
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  



 

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

/ 
## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  
### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
- Pourquoi interdit-on la récursion ? 
- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  
```dans bind/config
options {
    directory "/var/cache/bind";
    recursion no;
    allow-query-cache { none; };
    allow-query { any;};
    version "not currently available";
};
zone "l2-5.ephec-ti.be." {
    type master;
    file "/etc/bind/ma-zone.zone";
    allow-transfer { none; };
};
```
fichier de zone dans bind/zones: 
```
$TTL 86400
@   IN  SOA ns1.l2-5.ephec-ti.be. admin.l2-5.ephec-ti.be. (
            2026031701 ; Serial (AAAAMMJJNN) - À incrémenter à chaque modif
            3600       ; Refresh
            1800       ; Retry
            604800     ; Expire
            86400 )    ; Minimum TTL

; Serveur de nom faisant autorité
@       IN  NS      ns1.l2-5.ephec-ti.be.

; Enregistrements A
ns1     IN  A       91.134.138.187
www     IN  A       91.134.138.187
mail    IN  A       91.134.138.187
```

 

réponse obtenu:
dig @localhost www.l2-5.ephec-ti.be
```
; <<>> DiG 9.18.44-1~deb12u1-Debian <<>> @localhost www.l2-5.ephec-ti.be
; (2 servers found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 64335
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ada41b66866cde3b0100000069b96a715d96eebdf77723e8 (good)
;; QUESTION SECTION:
;www.l2-5.ephec-ti.be.          IN      A

;; ANSWER SECTION:
www.l2-5.ephec-ti.be.   86400   IN      A       91.134.138.187

;; Query time: 0 msec
;; SERVER: ::1#53(localhost) (UDP)
;; WHEN: Tue Mar 17 14:51:29 UTC 2026
;; MSG SIZE  rcvd: 93
```
fichier docker-compose:

```
services:
  dns:
    image: internetsystemsconsortium/bind9:9.18
    container_name: dns-server
    restart: always
    ports:
      - "53:53/udp"
      - "53:53/tcp"
    volumes:
      - ./bind/config:/etc/bind
      - ./bind/zones:/var/lib/bind
      - ./bind/logs:/var/log/bind
```
dockerfile:

```
FROM internetsystemsconsortium/bind9:9.18

# Copie des configurations
ADD config/named.conf /etc/bind/named.conf
ADD zones/ma-zone.zone /etc/bind/ma-zone.zone

# Droits d'accès
RUN chown -R bind:bind /etc/bind/

# On utilise une version plus simple du CMD qui ne rentre pas en conflit
# avec l'entrypoint de l'image de base
CMD ["-g", "-c", "/etc/bind/named.conf", "-u", "bind"]

```
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
- Comment avez-vous validé votre image ? 
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  