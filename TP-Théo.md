# TP4 : Mise en place et sécurisation du DNS public

**Noms des auteurs :** Groupe l2-5  
**Date de réalisation :** 18 mars 2026  

---

## 1. Installation et configuration de Bind

### 1.1 Préparation

**Organisation du VPS :**  
Un répertoire unique ~/bind contenant le Dockerfile, le fichier named.conf et le fichier de zone l1-1.zone.

**Structure Github :**  
Un dossier bind/ à la racine du dépôt contenant tous les fichiers de configuration pour permettre la reproductibilité.

**Méthode de configuration :**  
Modification des fichiers en local via nano, puis reconstruction de l'image Docker avec docker build pour appliquer les changements.

---

### 1.2 Mise en place du serveur autoritaire

#### 1.2.1 Premier test du container

On observe que le container Bind par défaut refuse les requêtes externes et n'a aucune zone configurée.  
Il attend des fichiers de configuration spécifiques pour devenir autoritaire.

---

#### 1.2.2 Configuration du mode autoritaire

**Instructions :**  
type master; (définit l'autorité)  
file "/etc/bind/l1-1.zone"; (pointe vers les données)

**Récursion :**  
On l'interdit (recursion no;) pour éviter que le serveur ne soit utilisé pour des attaques par amplification (DDoS) et pour économiser des ressources.

**Zone inverse :**  
Non, car nous ne gérons pas le bloc d'adresses IP (propriété de l'hébergeur).

---

#### Fichier named.conf

options {
    directory "/var/cache/bind";
    version "not currently available";
    allow-query { any; };
    allow-query-cache { none; };
    recursion no;
};

zone "l2-5.ephec-ti.be." {
    type master;
    file "/etc/bind/l2-5.zone";
    allow-transfer { none; };
    inline-signing yes;
    dnssec-policy default;
};

---

#### Fichier de zone l1-1.zone

GNU nano 7.2                                            l2-5.zone
$TTL 86400
@   IN  SOA  ns2.l2-5.ephec-ti.be. admin.l2-5.ephec-ti.be. (
            2026040101
            3600
            900
            604800
            86400 )

@       IN  NS      ns2.l2-5.ephec-ti.be.

ns2     IN  A       91.134.137.136
@       IN  A       91.134.137.136
www     IN  A       91.134.137.136

---

#### Bilan de la validation

**Commandes :**  
named-checkconf  
named-checkzone  

**Résultats :**  
Statut OK. Le serveur est prêt à répondre.

**Logs :**  
Consultables via docker logs dns.

---

#### 1.2.3 Construction de l'image

**Dockerfile :**  
Utilise FROM bind9, copie les fichiers de conf et change les droits avec chown.

**Validation :**  
docker ps (container "Up")  
dig @localhost www.l1-1.ephec-ti.be  

---

### 1.3 Délégation de la zone

**Records transférés au prof (zone parente) :**

l2-5              IN    NS    ns2.l2-5.ephec-ti.be.
ns2.l2-5      IN    A     91.134.137.136

---

### 1.4 Validation Zonemaster

**Signification :**  
Vérifie la connectivité (port 53), la cohérence de la délégation et la validité du DNSSEC.

**Bilan :**  
Tout est vert, sauf un avertissement sur le serveur unique (pas de redondance).

---

## 2. Sécurisation DNSSEC

### 2.1 Génération des clés

**Modifications :**  
dnssec-policy default;  
inline-signing yes;  

**Changements :**  
Bind a généré automatiquement des fichiers .key et .private dans /var/cache/bind.  
Les réponses contiennent désormais des signatures RRSIG.

---

### 2.2 Validation via la zone parente

**Procédure :**  
Commande dnssec-dsfromkey sur la clé KSK dans le container.

**Record DS :**

l2-5.ephec-ti.be. IN DS 29744 13 2 3A9B03366F88D8903AD290E86CAB01B56445D0BE37A49CC0B3860569A6E643B1

---

### 2.3 Tester la sécurisation

dig +dnssec montre les signatures  
delv confirme la validité de la chaîne de confiance  
DNSViz permet une visualisation graphique de la signature de la zone  

---

### 2.4 Configurer un résolveur

**Instruction Bind :**

    dnssec-validation auto;

(ou yes; dans le bloc options)