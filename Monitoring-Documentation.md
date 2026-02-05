## 1. L'Architecture (La "Stack")

Graylog ne fonctionne pas seul. Il s'appuie sur trois composants majeurs :

1. **Graylog Server** : Le cerveau. Il reçoit les logs, les traite via des "pipelines" et gère l'interface web.
2. **OpenSearch (ou Elasticsearch)** : Le moteur de stockage et de recherche. C'est là que vos logs sont indexés pour être retrouvés en un clic.
3. **PostGress** : La base de données de configuration. Elle stocke vos utilisateurs, vos alertes et vos tableaux de bord (mais pas les logs eux-mêmes).

---

## 2. Concepts Clés

Pour maîtriser Graylog, il faut comprendre ces quatre piliers :

* **Inputs (Entrées)** : Les "portes d'entrée". Vous configurez Graylog pour écouter sur un port spécifique (ex: UDP 1514 pour Syslog, GELF pour Docker).
* **Streams (Flux)** : Le tri sélectif. Vous définissez des règles pour envoyer certains logs dans des catégories (ex: tous les logs de "Production" dans un stream dédié).
* **Extractors & Pipelines** : Le nettoyage. Ils permettent de découper un message brut pour en extraire des champs précis (ex: extraire l'IP d'un log Apache pour en faire un champ `source_ip`).
* **Dashboards** : La visualisation. Des widgets (graphiques, compteurs, cartes) pour surveiller l'état de votre infrastructure d'un coup d'œil.

---

## 3. Pourquoi choisir Graylog ? (Comparatif)

| Fonctionnalité | Graylog | ELK Stack (Logstash/Kibana, zabbix, locki) |
| --- | --- | --- |
| **Facilité** | Interface Web tout-en-un. | Plus complexe (plusieurs outils séparés). |
| **Alerting** | Inclus nativement (Email, Slack, HTTP). | Souvent payant ou via plugins tiers. |
| **Permissions** | Gestion fine des rôles (RBAC) simple. | Parfois complexe à configurer en gratuit. |
| **Performance** | Excellent pour les gros volumes de texte. | Très puissant mais gourmand en ressources. |
