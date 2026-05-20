# Rapport de résolution de bug 

- Nom du groupe : 2TL2-5
- Auteurs du rapport : Carlier Néo, Haulet Nicolas, Lambert Théo
- Lien vers l'issue Github du bug considéré : https://github.com/EphecLLN/tps-admin-ii-2026-2tm1-3/wiki/Bug-report

## 1. Retour sur la reproduction du bug

La procédure de reproduction fournie par le groupe 2TM1-3 était très précise, bien que nous ayons dû adaptez légèrement le fichier `docker-compose.yaml` pour correspondre à notre environnement local (remplacement des directives `build` par des `images:`).
Nous avons donc réussi à reproduire le bug en forçant un redémarrage de Nginx
## 2. Analyse du problèmeTM

### Premier symptôme : crash du DNS Interne
- Commande : `docker compose logs nginx` (sur le VPS)
- Résultat obtenu : `nginx: [emerg] host not found in upstream "php" in /etc/nginx/conf.d/default.conf:19`
- Conclusions : Nginx essaie de valider sa configuration au démarrage mais le conteneur php n'a pas finit de démarrer => Nginx ne trouve pas l'hête php et crash

### Second symptôme : Problème SSL
- Commande : `curl -Iv https://localhost`
- Résultat obtenu : `NET::ERR_CERT_REVOKED` (ou erreur de certificat vide)
- Conclusions : Le certificat monté dans le conteneur est soit invalide, soit révoqué par l'autorité. L'accès sécurisé est bloqué par le navigateur

### Troisième symptôme : Droits sudo
- Commande : `sudo certbot renew` (via utilisateur `userbasic`)
- Résultat obtenu : `userbasic is not in the sudoers file`
- Conclusion : L'utilisateur de maintenance n'a pas les privilèges suffisants pour effectuer les tâches d'administration système sur l'hôte.

## 3. Explication du problème 

- Le bug : Absence de la directive `depends_on` dans le service Nginx et une configuration SSL pointant vers un certificat révoqué sans droits d'administration pour le renouveler

- L'explication : Docker lance les conteneurs en parallèle. Sans ordre explicite, Nginx tente de contacter PHP avant que ce dernier ne soit enregistré dans le réseau. Nginx considère cela comme une erreur de configuration fatale.
2. SSL : Un certificat révoqué est considéré comme une menace de sécurité majeure, rendant le site inaccessible en HTTPS. L'impossibilité d'utiliser `sudo` empêche toute correction par l'utilisateur standard

# 4. Correction du bug
```
1. Dans `docker-compose.yaml` rajouter la directive `depends_on` pour forcer Nginx à attendre PHP
nginx:
  depends_on:
    - php
```
2. Nous avons généré un certificat auto-signé pour remplacer le certificat révoqué
# 5. Validation

## Procédure
*Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.*  
1. Vérifier les statuts : `docker-compose ps`
<img width="1488" height="283" alt="image" src="https://github.com/user-attachments/assets/936ddbba-47ed-413c-8e77-ce88cf562505" />

2. Vérifier les logs : `docker-compose logs nginx`
<img width="1440" height="467" alt="image" src="https://github.com/user-attachments/assets/b8d06f8d-caab-4da8-b378-742e1926dd4b" />

3. Vérifier l'accès : `curl -I http://localhost`
<img width="837" height="217" alt="image" src="https://github.com/user-attachments/assets/ea577142-262d-459f-a685-01c975f4cf3f" />

