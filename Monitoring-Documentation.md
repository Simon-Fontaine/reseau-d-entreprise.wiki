 # Solution de Gestion des Logs : Graylog 

Nous avons choisi **Graylog** comme solution de gestion centralisée des journaux (Log Management) afin de collecter, indexer et analyser en temps réel les événements générés par l'ensemble de notre infrastructure. Cette solution complète notre supervision Zabbix en apportant une visibilité sur le "discours" des machines.

## 1. L'Architecture (La "Stack")

Graylog sera déployé sur une **VM dédiée** (monitoring, en trusted) et s'appuie sur trois composants majeurs travaillant de concert :

1. **Graylog Server** : Le cerveau de la solution. Il reçoit les logs, les traite via des "pipelines" et gère l'interface web (accessible via `http://10.0.60.62`).
2. **OpenSearch (ou Elasticsearch)** : Le moteur de stockage et de recherche. C'est là que les logs sont indexés pour être retrouvés en un clic grâce à une base de données orientée document.
3. **MongoDB** : La base de données de configuration. Elle stocke les utilisateurs, les alertes et les tableaux de bord (mais pas les logs eux-mêmes).

---

## 2. Concepts Clés de Fonctionnement

Pour maîtriser le flux de données dans Graylog, nous utilisons quatre piliers technologiques :

* **Inputs (Entrées)** : Les "portes d'entrée". Nous configurons Graylog pour écouter sur des ports spécifiques selon le protocole (ex: UDP 1514 pour Syslog, GELF pour les conteneurs, ou Beats pour les agents Windows/Linux).
* **Streams (Flux)** : Le tri sélectif. Des règles automatiques envoient les logs dans des catégories logiques (ex: Stream "Sécurité AD" ou Stream "Erreurs Web DMZ").
* **Extractors & Pipelines** : Le nettoyage et l'enrichissement. Ils permettent de découper un message brut pour en extraire des champs précis (ex: isoler l'adresse IP d'un log Apache pour créer un champ `client_ip` réutilisable).
* **Dashboards** : La visualisation. Des widgets (graphiques, compteurs, cartes) permettent de surveiller l'état de l'infrastructure d'un coup d'œil.

---

## 3. Pourquoi choisir Graylog ? (Comparatif)

Le choix de Graylog face à d'autres solutions (comme la stack ELK ou Loki) s'appuie sur sa simplicité opérationnelle :

| Fonctionnalité | Graylog | ELK Stack / Loki |
| --- | --- | --- |
| **Facilité** | Interface Web tout-en-un pour tout configurer. | Plus complexe (plusieurs outils séparés). |
| **Alerting** | Inclus nativement (Email, Slack, HTTP). | Souvent payant ou via plugins tiers. |
| **Permissions** | Gestion fine des rôles (RBAC) simple et native. | Parfois complexe à configurer en version gratuite. |
| **Performance** | Excellent pour les gros volumes de texte indexé. | Très puissant mais souvent plus gourmand en ressources. |

---

## 4. Objectifs Fonctionnels

L'implémentation de cette solution nous permet de :

* **Centraliser** tous les journaux pour éviter la connexion individuelle sur chaque machine.
* **Corréler les événements** : Faire le lien entre une erreur réseau et une panne applicative.
* **Investigation (Forensics)** : Rechercher l'origine d'un incident passé avec précision.
* **Réactivité** : Déclencher des alertes sur des mots-clés critiques (ex: "Unauthorized", "Critical").

