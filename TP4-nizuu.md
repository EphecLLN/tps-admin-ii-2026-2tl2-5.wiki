# Documentation des Travaux Pratiques : Docker, Sécurisation VPS et DNS

**Auteurs :** 
**Date :** Mars 2026  
**Objectif :** Mise en place d'une infrastructure conteneurisée et sécurisation des services.

---

## 1. Premier Container : Apprentissage de Docker

### 1.1 Hello World
Lorsqu'on lance la commande `docker run hello-world`, Docker télécharge l'image depuis le registre, crée une instance appelée **container** et l'exécute.
* **Instance observée :** `sweet_shtern` (nom généré aléatoirement).
* **Comportement :** Le container affiche un message de succès puis s'arrête (état `Exited`).

### 1.2 Observation et Gestion
| Information | Valeur / Commande |
| :--- | :--- |
| **Identifiant** | `08b39ddd2b3d9453e5e33a226f8f8b620ba8e4ee787ae155fd8d294726ec329d` |
| **Nom du container** | `sweet_shtern` |
| **État** | `Up` (ou `Exited` après exécution) |
| **Image utilisée** | `hello-world` |
| **Commande exécutée** | `ls -a` (ou le point d'entrée par défaut) |

> **Nettoyage :** Pour supprimer une image inutile et libérer de l'espace disque, on utilise : `docker rmi [ID_IMAGE]`.

---

## 2. Utilisation Avancée des Containers

### 2.1 Interaction (`-it`)
* **Options :** `-i` (interactif) permet d'envoyer des entrées au container ; `-t` (tty) simule un terminal pour l'utilisateur.
* **Processus internes :**
    * PID 1 : `bash`
    * PID 9 : `/bin/sh`
    * PID 15 : `ps aux`
* **Utilisateur :** Par défaut, nous sommes connectés en `root`.

### 2.2 Réseau et Services
* **IP du container :**