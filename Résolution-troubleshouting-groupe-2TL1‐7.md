# Rapport de résolution de bug 

- **Nom du groupe :** 2TL2-5
- **Auteurs du rapport :** Carlier Néo, Haulet Nicolas, Lambert Théo
- **Lien vers le wiki Github :** https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-7/wiki/Bug-Report
- **IA :** Utilisation de l'ia pour la correction d'orthographe

## 1. Retour sur la reproduction du bug

Nous avons cloné le repository du groupe 7 et déployé l'infrastructure complète (Web, PHP, MariaDB et Mailserver) sur notre VPS. Malgré plusieurs tentatives de requêtes sur la page `products.php`, nous n'avons pas pu constater l'erreur **502 Bad Gateway** décrite. 

**Analyse de la non-reproduction :** Sur notre VPS, Docker a attribué des plages d'adresses IP distinctes aux réseaux :
- Réseau Mail (`files_default`) : `192.168.128.0/20`
- Réseau Web (`tp5_default`) : `192.168.144.0/20`

Comme il n'y a pas de chevauchement de sous-réseau sur notre instance, le routage s'effectue correctement.

## 2. Analyse du problème

### Premier symptôme : Vérification de la connectivité applicative (Logs Nginx)
- **Commande :** `docker logs tp5-web-1` (exécutée sur le VPS de destination après déploiement).
- **Résultat obtenu :** Toutes les requêtes vers `/products.php` retournent un code de succès `200`.
    - *Extrait des logs :* `[www.l1-7.ephec-ti.be] 192.168.144.1 [...] 200 "HEAD /products.php HTTP/1.1"`.
- **Conclusions :** - Le symptôme "502 Bad Gateway" décrit par le groupe auteur n'est pas présent chez nous.
    - La communication entre le serveur Nginx et l'upstream PHP-FPM est stable et fonctionnelle.

### Second symptôme : Analyse de l'adressage des réseaux Docker
- **Commande :** `docker network inspect <network_id> --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'`.
- **Résultat obtenu :** - Réseau Mail (`files_default`) : `192.168.128.0/20`.
    - Réseau Web (`tp5_default`) : `192.168.144.0/20`.
- **Conclusions :** - Les deux réseaux utilisent des plages d'adresses IP distinctes qui ne se chevauchent pas.
    - L'absence de conflit de sous-réseaux (Subnet overlap) sur notre VPS explique pourquoi le bug de routage intermittent n'apparaît pas.

### Troisième symptôme : Inspection de l'état et de l'IP des containers
- **Commande :** `docker ps` et inspection personnalisée des adresses IP.
- **Résultat obtenu :** - Le container `tp5-php-1` est bien `Up` et possède l'IP `192.168.144.3`.
    - Le container `tp5-web-1` possède l'IP `192.168.144.4`.
- **Conclusions :** - Les services sont correctement isolés au sein de leur réseau respectif.
    - Nginx parvient à résoudre le nom de service `php` vers l'IP correcte (`192.168.144.3`) sans interférence du réseau mailserver.

## 3. Explication du problème 

- **Le bug en lui-même :** Conflit de routage dû à un chevauchement de sous-réseaux Docker attribués automatiquement.
- **L'explication :** Lorsque le serveur mail a été ajouté, Docker a généré un nouveau réseau (`mailserver_default`). Sur le VPS du groupe 7, ce réseau a probablement reçu un sous-réseau identique ou proche de celui du projet Web (`web_net`). En conséquence, le kernel Linux ne peut plus garantir que les paquets destinés à l'IP de PHP (`172.20.0.3`) sont envoyés sur la bonne interface bridge, provoquant des erreurs 502 intermittentes.

## 4. Correction du bug
Une solution possible consiste à supprimer l'incertitude liée à l'attribution automatique des IPs par Docker. Il faut définir explicitement des sous-réseaux différents pour chaque projet dans les fichiers `docker-compose.yml` :

1. Dans le projet **Web**, fixer le subnet :
```yaml
networks:
  web_net:
    ipam:
      config:
        - subnet: 172.20.0.0/24 
```

## 5. Validation

### Procédure

1. **Vérification de l'isolation des réseaux** : Lister les réseaux Docker actifs et inspecter leurs sous-réseaux respectifs pour s'assurer qu'aucun chevauchement n'existe.
2. **Test de stabilité de la page dynamique** : Effectuer une série de requêtes HTTP (boucle curl) sur la page `products.php` pour valider l'absence d'erreurs 502 intermittentes.
3. **Vérification des logs en temps réel** : Surveiller les logs du container Nginx pendant les requêtes pour confirmer l'absence de timeouts vers l'upstream.

### Vérification

- **Réseaux isolés** : L'inspection des réseaux sur notre VPS confirme que Docker a attribué des plages IP distinctes, évitant ainsi le conflit de routage :
    - Réseau Mail (`files_default`) : `192.168.128.0/20`
    - Réseau Web (`tp5_default`) : `192.168.144.0/20`

- **Stabilité applicative** : L'exécution d'une boucle de tests montre un succès systématique.
    - **Commande** : `for i in {1..10}; do curl -s -I -H "Host: www.l1-7.ephec-ti.be" http://localhost/products.php | grep HTTP; done`
    - **Résultat** : 10 requêtes effectuées, 10 réponses `HTTP/1.1 200 OK` obtenues.

- **Absence d'erreurs upstream** : Les logs du container `tp5-web-1` ne présentent aucune trace de l'erreur `110: Connection timed out` vers l'IP `192.168.144.3` de PHP.