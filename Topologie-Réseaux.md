# Topologie Réseaux

## Schéma Réseau Physique

<img alt="SchemaPhysique" src="https://github.com/user-attachments/assets/e7ccb819-b0fa-4540-a7ff-887e15bee6ff" />


### 1. La Bordure et la Sécurité (Internet)


Au centre-droit du schéma physique, on trouve l'accès vers l'extérieur :

- **Le Globe** : Représente Internet.
- **Le Routeur** : Il fait le lien entre votre réseau interne et le monde extérieur.
- **Le Pare-feu (Firewall) central (pfSense)** : C'est le cœur de la sécurité. Tout le trafic entre les différentes zones (DMZ, réseau local, serveurs) passe par lui pour être filtré.

### 2. L'Infrastructure de Virtualisation (Proxmox)
Sur la gauche, on voit la partie "Serveurs" :

- **Proxmox 1 & 2** : Ce sont vos hyperviseurs physiques qui hébergent les machines virtuelles (VM).
- **Segmentation** : On note une segmentation par zones pour le management (MGM), les services exposés (DMZ), les applications (Server) et les données (Database).
- **Reverse Proxy + DNS Externe** : Situé en haut à gauche, il sert de point d'entrée pour les requêtes venant d'internet, les dirigeant vers les bons services internes.

### 3. Le Réseau Local (LAN)
En bas à droite, on voit le réseau utilisateur :

- Un switch distribue la connexion à plusieurs postes de travail (PC).
- Ce réseau est relié au pare-feu central, permettant de contrôler précisément l'accès aux serveurs ou à internet selon le département.

## Schéma Réseau Logique
<img alt="schemaLogique" src="https://github.com/user-attachments/assets/ed267f21-a9cb-4d73-910c-6cfb284dd283" />



### 1. Cœur de Réseau et Sécurité
Le centre de l'architecture repose sur une pile de sécurité et de routage :

- **Pare-feu pfSense** : Gère la sécurité périmétrale et le routage entre les différents réseaux.
- **Commutateur de distribution** : Fait le pont entre le pare-feu et les switchs d'accès (MGM, SERVER, LAN).
- **Segmentation par VLANs** : Les réseaux sont numérotés pour isoler les flux critiques des flux utilisateurs.

### 2. Infrastructure de Virtualisation et Stockage

- **Proxmox 1 & 2** : Reliés aux switchs MGM et SERVER pour assurer les services d'annuaire et de mail.
- **Lien MIG (Migration)** : Un câble direct relie les deux nœuds pour la réplication ou la migration à chaud des VM sans encombrer le réseau de production.
- **TrueNAS** : Serveur de stockage centralisé (NFS/iSCSI) pour les images et disques virtuels, relié au réseau de management.

## Plan d'Adressage IP

Ce plan d'adressage utilise une structure `10.VLAN.0.x` pour garantir une isolation conforme aux demandes de la direction.

### 1. WAN (Interface Publique)

| Paramètre       | Valeur              | Source      |
|-----------------|---------------------|-------------|
| IP WAN (Firewall) | 193.190.65.85 (ou 86) | Assignation Lab |
| Passerelle (GW) | 193.190.65.81       |             |
| Masque          | /29 (255.255.255.248) |         |

**Note** : IP lab = 193.190.65.83 (lab-01)

### 2. Réseaux Internes (VLANs)

| VLAN | Nom       | Réseau         | Passerelle (pfSense) | Usage                              |
|------|-----------|----------------|---------------------|------------------------------------|
| 10   | MGM       | 10.10.0.0/24   | 10.10.0.1           | Management (Proxmox, Switches)     |
| 20   | SERVER    | 10.20.0.0/24   | 10.20.0.1           | AD, LDAP, Mail, DNS Interne        |
| 30   | DMZ       | 10.30.0.0/24   | 10.30.0.1           | Reverse Proxy, Site Web, DNS Externe |
| 40   | DATABASE  | 10.40.0.0/24   | 10.40.0.1           | Bases de données sécurisées        |
| 100  | MARKET    | 10.100.0.0/24  | 10.100.0.1          | Département Marketing              |
| 110  | DEV       | 10.110.0.0/24  | 10.110.0.1          | Département Développement          |
| 120  | ADMIN     | 10.120.0.0/24  | 10.120.0.1          | Direction et Administration        |
| 130  | FORMATEUR | 10.130.0.0/24  | 10.130.0.1          | Équipe pédagogique                 |
| 140  | COMPTABLE | 10.140.0.0/24  | 10.140.0.1          | Comptabilité et Finance            |
| 150  | GUEST     | 10.150.0.0/24  | 10.150.0.1          | Invités (Pas de dossier partagé)   |

### 3. IP Statiques des Serveurs

| Équipement  | VLAN | Adresse IP   | Rôle                          |
|-------------|------|--------------|-------------------------------|
| AD-DC-01    | 20   | 10.20.0.10   | Contrôleur de Domaine & DNS Interne |
| SRV-MAIL    | 20   | 10.20.0.20   | Serveur de messagerie (SMTP)  |
| SRV-MONIT   | 20   | 10.20.0.50   | Zabbix & Syslog Centralisé    |
| REV-PROXY   | 30   | 10.30.0.10   | Nginx/HAProxy (SSL/Portail)   |
| SRV-WEB     | 30   | 10.30.0.20   | Portail de formation en ligne |
| DB-SQL-01   | 40   | 10.40.0.10   | Base de données SQL           |