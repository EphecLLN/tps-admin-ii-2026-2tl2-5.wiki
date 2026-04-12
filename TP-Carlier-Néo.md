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



### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container?  -172.17.0.3
2.  Votre container a-t'il des **ports** ouverts?  -non















# TP3 : Sécurisation des VPS

Noms des auteurs :  Carlier Néo
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

- sudo adduser "nom_user" 
- sudo usermod -aG "nom_group" "nom_user"
- groups "nom_user"  (voir les groups du user)




## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 
# # TP4 : Mise en place et sécurisation du DNS public

# Supprimer le conteneur conflictuel : docker rm -f dns --> dns=nom du docker a supp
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



Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository. 
NAMED.CONF 
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
logging {
    channel stderr_log {
        stderr;
        severity debug; # On met en debug pour tout voir
    };
    category default { stderr_log; };
    category config { stderr_log; };
};


NAMED.CONF.LOCAL
zone "l2-5.ephec-ti.be" {
    type master;
    file "/var/lib/bind/ma-zone.zone"; 
    
    dnssec-policy default;
    inline-signing yes;

    allow-transfer { 91.134.137.235; 91.134.137.136; };
    also-notify { 91.134.137.235; 91.134.137.136; };
    notify yes;
};

fichier de zone dans bind/zones: 

Pas oublier : $TTL 86400
@=raccourci pour nom de zone
@   IN  SOA ns1.l2-5.ephec-ti.be. admin.l2-5.ephec-ti.be. (
            2026031701 ; Serial (AAAAMMJJNN) - À incrémenter à chaque modif
            3600       ; Refresh
            1800       ; Retry
            604800     ; Expire
            86400 )    ; Minimum TTL
--> carte d'indentité de la de la zone

; Serveur DNS maitre
@       IN  NS      ns1.l2-5.ephec-ti.be.

; Enregistrements A (pour IPV4) avec adresse du vps pour les différent hôtes
ns1     IN  A       91.134.138.187 --> ns1=mon serveur
www     IN  A       91.134.138.187
mail    IN  A       91.134.138.187


 

pour tester
dig @localhost www.l2-5.ephec-ti.be


fichier docker-compose:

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

dockerfile:

importer depuis l'image en /bind:9.18

 Copie des configurations avec des ADD
fichier de config --> /bind
fichier de zone --> /bind

# Droits d'accès
donner droits(chown) de R au /etc/bind avec bind:bind et RUN devant


 On utilise CMD 
 avec l'entrypoint de l'image de base
CMD ["-g", "-c", "/etc/bind/named.conf", "-u", "bind"]

Construire une image docker: docker build -t "nom_image" . (POINT ULTRA IMPORTANT)

lancer le conteneur :docker run -d \
  --name mon-dns-container \ (nom du conteneur)
  -p 53:53/udp \ (port utilisé)
  -p 53:53/tcp \
  --restart always \
  "nom_image"

ouvrir le firewall si nécessaire pour les ports utilisé: sudo ufw allow 53/udp
sudo ufw allow 53/tcp besoin du droit admin

fichier docker_compose.yml:
services:
  dns:
    image: internetsystemsconsortium/bind9:9.18
    restart: always
    ports:
      - "53:53/udp"
      - "53:53/tcp"
    volumes:
      - ./bind/config:/etc/bind
      - ./bind/zones:/var/lib/bind
      - ./bind/logs:/var/log/bind
    networks:
      - dmz

  web:
    build: ./web 
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./web/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./web/html:/var/www/html
      - ./letsencrypt:/etc/letsencrypt:ro --> les certificats de sécurité
    networks:
      - dmz
  db:
    image: mariadb:11.1
    restart: always
    env_file:
      - ./db/root.env
      - ./db.env    ---> Fichiers ou sont stocker les infos de la db
    volumes: 
      - ./db/sql:/docker-entrypoint-initdb.d/
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf:ro
      - db_data:/var/lib/mysql
    networks:
      - db_net


  php:
    build: ./php
    restart: always
    volumes:
      - ./web/html:/var/www/html
    env_file:
      - ./db.env
    networks:
      db_net:
  mailserver:
    image: mailserver/docker-mailserver:latest
    container_name: mailserver
    hostname: mail
    domainname: l2-5.ephec-ti.be
    ports:
      - "25:25"
      - "143:143"
      - "587:587"
      - "993:993"
      - "465:465"
    volumes:
      - ./mail/docker-data/dms/config:/tmp/docker-mailserver
      - ./mail/docker-data/dms/mail-data:/var/mail
      - ./mail/docker-data/dms/mail-state:/var/mail-state
      - ./mail/docker-data/dms/mail-logs:/var/log/mail
      - /etc/localtime:/etc/localtime:ro
      - ./letsencrypt:/etc/letsencrypt:ro   --> certificats de sécurité
    environment:
      - ENABLE_OPENDKIM=1
      - ENABLE_FAIL2BAN=1
      - ENABLE_SASLAUTHD=0
      - ENABLE_SPAMASSASSIN=1
      - ENABLE_AMAVIS=1
      - SA_SPAM_SUBJECT=***SPAM***
      - SPOOF_PROTECTION=0
      - SSL_TYPE=manual
      - SSL_CERT_PATH=/etc/letsencrypt/live/l2-5.ephec-ti.be/fullchain.pem
      - SSL_KEY_PATH=/etc/letsencrypt/live/l2-5.ephec-ti.be/privkey.pem
    networks:
      - dmz
    restart: always
      

networks:
  dmz:
  db_net:
    
volumes:
  db_data:

DNSSEC:
l2-5.ephec-ti.be. IN DS 63305 13 2 66FAC5499C0345AB5277A9919A3F34378B9BD35BF8BB57C98B78133A82E46BF8
