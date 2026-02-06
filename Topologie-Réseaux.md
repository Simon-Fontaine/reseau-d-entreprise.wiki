# Topologie Réseaux

## Schéma Réseau Physique

<img alt="SchemaPhysique" src="https://github.com/user-attachments/assets/e7ccb819-b0fa-4540-a7ff-887e15bee6ff" />

## Schéma Réseau Logique
<img alt="schemaLogique" src="https://github.com/user-attachments/assets/ed267f21-a9cb-4d73-910c-6cfb284dd283" />

## Plan d'Adressage IP

Ce plan d'adressage utilise une structure `10.VLAN.0.x` pour garantir une isolation conforme aux demandes de la direction.

### 1. WAN (Interface Publique)

| Paramètre       | Valeur              | Source      |
|-----------------|---------------------|-------------|
| IP WAN (Firewall) | 193.190.65.83 | Assignation Lab |
| Passerelle (GW) | 193.190.65.81       |             |
| Masque          | /29 (255.255.255.248) |         |

**Note** : IP lab = 193.190.65.83 (lab-01)

### 2. Réseaux Internes (VLANs)

| VLAN | Nom       | Réseau         | Passerelle (pfSense) | Usage                              |
|------|-----------|----------------|---------------------|------------------------------------|
| 10   | MGM       | 10.0.10.0/24   | 10.0.10.1           | Management (Proxmox, Switches)     |
| 20   | SERVER    | 10.0.20.0/24   | 10.0.20.1           | AD, LDAP, DNS Interne        |
| 30   | DMZ       | 10.0.30.0/24   | 10.0.30.1           | Reverse Proxy, Site Web, DNS Externe |
| 40   | DATABASE  | 10.0.40.0/24   | 10.0.40.1           | Bases de données sécurisées        |
| 100  | MARKET    | 10.0.100.0/24  | 10.0.100.1          | Département Marketing              |
| 110  | DEV       | 10.0.110.0/24  | 10.0.110.1          | Département Développement          |
| 120  | ADMIN     | 10.0.120.0/24  | 10.0.120.1          | Direction et Administration        |
| 130  | FORMATEUR | 10.0.130.0/24  | 10.0.130.1          | Équipe pédagogique                 |
| 140  | COMPTABLE | 10.0.140.0/24  | 10.0.140.1          | Comptabilité et Finance            |
| 150  | GUEST     | 10.0.150.0/24  | 10.0.150.1          | Invités (Pas de dossier partagé)   |

### 3. IP Statiques des Serveurs

| Équipement  | VLAN | Adresse IP   | Rôle                          |
|-------------|------|--------------|-------------------------------|
| AD-DC-01    | DMZ   | 10.5.0.100   | Contrôleur de Domaine & DNS Interne, read-only |
| AD-DC-02   | Trusted   | 10.0.40.90   | Contrôleur de Domaine |
| SRV-MONIT   | 20   | 10.0.20.50   | Zabbix    |
| REV-PROXY   | 30   | 10.0.30.10   | Nginx/(SSL/Portail)   |
| SRV-WEB     | 30   | 10.0.30.20   | Portail de formation en ligne |
| SRV-DMZ     | X   | 10.05.0.0/24   ||

### 4. Diagramme de flux
<img alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/c3a55018-4791-4b71-b2de-62c6635c3d27" />
