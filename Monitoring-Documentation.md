# Monitoring et Supervision (Zabbix)

## 1. Présentation du service

Conformément aux exigences du projet, un outil de monitoring a été mis en place afin de surveiller les ressources serveurs et réseaux.
Nous avons choisi **Zabbix** pour sa flexibilité et sa capacité à centraliser les données de performance de l’ensemble de l’infrastructure de la **Société A**.

## 2. Architecture et installation

* **Serveur Zabbix**
  Installé sur une machine virtuelle dédiée (Debian/Ubuntu) via **Proxmox**.

* **Base de données**
  MySQL ou PostgreSQL pour le stockage des historiques de logs et de performance.

* **Interface Web**
  Accessible via le Reverse Proxy avec un certificat SSL valide.

> **Capture d’écran requise :** tableau de bord principal (Dashboard) montrant l’état de santé global du réseau.

## 3. Périmètre de surveillance

Le monitoring s’articule autour des points critiques suivants :

* **Disponibilité (ICMP)**
  Vérification de l’état *Up / Down* de toutes les machines (Firewall, DC, Web, Mail).

* **Ressources systèmes**

  * Utilisation du **CPU**
  * Utilisation de la **RAM**
  * Occupation des **espaces disques** (alerte si > 80 %)

* **Services réseau**
  Surveillance des ports critiques :

  * HTTP : 80 / 443
  * LDAP : 389
  * SMTP : 25
  * DNS : 53

* **Équipements réseau**
  Monitoring du trafic sur les interfaces WAN et LAN du **pfSense** via **SNMP**.

## 4. Alerting et seuils

Des déclencheurs (*Triggers*) ont été configurés afin de prévenir l’équipe en cas d’anomalie :

* **Niveau "Average"**

  * Service web injoignable
  * CPU élevé (> 90 % pendant 5 minutes)

* **Niveau "High"**

  * Espace disque saturé sur le serveur de logs ou de messagerie

* **Niveau "Disaster"**

  * Firewall ou Contrôleur de Domaine injoignable

> **Capture d’écran requise :** configuration d’un trigger spécifique (ex. charge CPU) et liste des derniers problèmes détectés.

## 5. Automatisation et scripts

Dans une optique de **bonnes pratiques (Best Practices)**, les éléments suivants sont utilisés :

* **Zabbix Agent**
  Déployé sur les serveurs **Windows (Active Directory)** et **Linux** pour une remontée de données précise.

* **Scripts d’automatisation**
  Scripts chargés de vérifier régulièrement la charge CPU et l’occupation disque, conformément au cahier des charges.
