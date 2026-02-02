# Topologie réseaux

## Schéma réseau Physique : 

<img alt="SchemaPhysique" src="https://github.com/user-attachments/assets/3a9e460a-57ee-4e0b-a89d-254f4b93544a" />

## 1. La Bordure et la Sécurité (Internet)

Au centre-droit, on trouve l'accès vers l'extérieur :

* **Le Globe :** Représente Internet.
* **Le Routeur :** Il fait le lien entre votre réseau interne et le monde extérieur.
* **Le Pare-feu (Firewall) central :** C'est le cœur de la sécurité. Tout le trafic entre les différentes zones (DMZ, réseau local, serveurs) passe par lui pour être filtré.

## 2. L'Infrastructure de Virtualisation (Proxmox)

Sur la gauche, on voit la partie "Serveurs" :

* **Proxmox 1 & 2 :** Ce sont vos hyperviseurs physiques qui hébergent les machines virtuelles (VM).
* **VLANs associés :** On note une segmentation par VLAN (MGM pour le management, DMZ pour les services exposés, Server pour les applications, et Database).
* **Reverse Proxy + DNS Externe :** Situé en haut à gauche, il sert de "réceptionniste" pour les requêtes venant d'internet, les dirigeant vers les bons services internes.

## 3. Segmentation par Switchs Virtuels (Bridges)

Le schéma utilise des ponts réseau (Linux Bridges) nommés `vmbr` pour isoler les services :

* **vmbr1 :** Semble lié au Reverse Proxy et à l'entrée du trafic externe.
* **vmbr2 :** Connecte le Serveur Web (API) et fait le lien vers les bases de données.
* **vmbr3 (Zone Sensible) :** On remarque un **deuxième pare-feu** entre `vmbr2` et `vmbr3`. Cela protège spécifiquement la **Base de Données**, le **Monitoring** et l'**AD (Active Directory)**. C'est une excellente pratique de "défense en profondeur".

## 4. Le Réseau Local (LAN)

En bas à droite, on voit le réseau utilisateur :

* Un switch distribue la connexion à plusieurs **postes de travail (PC)**.
* Ce réseau est relié au pare-feu central, ce qui permet de contrôler précisément à quels serveurs ou à quelles parties d'internet les employés ont accès.

## Schéma Réseau logique : 

<img alt="schemaLogique" src="https://github.com/user-attachments/assets/08101866-bf95-4ba0-b02a-a6017b72db53" />

Voici l'analyse détaillée :

## 1. Cœur de Réseau et Sécurité

Le centre de l'architecture repose sur une pile de sécurité et de routage :

* **Pare-feu PfSense :** C'est lui qui gère désormais officiellement la sécurité périmétrale et le routage entre les différents réseaux.
* **Commutateur de distribution (L3/Core) :** Placé juste derrière le PfSense, il fait le pont entre le pare-feu et les switchs d'accès (MGM, SERVER, LAN).
* **Segmentation par VLANs :** Le schéma liste explicitement la numérotation des réseaux, ce qui est crucial pour la configuration :
* **Système :** MGM (10), SERVER (20), DMZ (30), DATABASE (40).
* **Utilisateurs :** MARKET (100), DEV (110), ADMIN (120), FORMATEUR (130), COMPTABLE (140), GUEST (150).



---

## 2. Infrastructure de Virtualisation et Stockage

On voit ici comment la haute disponibilité et le stockage sont physiquement organisés :

* **Proxmox 1 & 2 :** Ils sont reliés directement au switch **MGM** (Management) et au switch **SERVER**.
* **Lien MIG (Migration) :** Un câble direct relie Proxmox 1 et Proxmox 2. C'est un lien dédié à la réplication ou à la migration à chaud (Live Migration) des VM, évitant ainsi d'encombrer le réseau de production.
* **TrueNAS :** L'ajout d'un serveur de stockage (probablement en NFS ou iSCSI). Il est relié au switch **MGM**, ce qui suggère qu'il sert de stockage centralisé pour les images ISO et les disques virtuels des deux nœuds Proxmox.

---

## 3. Le Réseau Local (Clients)

La partie basse du schéma détaille la distribution pour les utilisateurs finaux :

* Les postes de travail sont reliés à un switch d'accès dédié.
* Grâce à la liste des VLANs à droite, on comprend que chaque département (Comptabilité, Dev, Admin, etc.) est isolé dans son propre sous-réseau, même s'ils partagent le même switch physique.
