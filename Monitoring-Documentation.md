 # Documentation Graylog

Nous avons choisi **Graylog** comme solution de gestion centralisée des journaux (Log Management) afin de collecter et analyser en temps réel les événements de l'ensemble de notre infrastructure.

## 1. L'Architecture (La "Stack")

Graylog sera déployé sur une **VM dédiée** (monitoring, en trusted) cependant pour l'instant il ne logs rien car il n'est pas relier a l'infra

---

## 3. Pourquoi choisir Graylog ? (Comparatif)

Le choix de Graylog face à d'autres solutions s'appuie sur sa simplicité opérationnelle :

| Fonctionnalité | Graylog | ELK Stack / Loki |
| --- | --- | --- |
| **Facilité** | Interface Web tout-en-un pour tout configurer. | Plus complexe (plusieurs outils séparés). |
| **Alerting** | Inclus nativement (Email, Slack, HTTP). | Souvent payant ou via plugins tiers. |
| **Permissions** | Gestion fine des rôles (RBAC) simple et native. | Parfois complexe à configurer en version gratuite. |
| **Performance** | Excellent pour les gros volumes de texte indexé. | Très puissant mais souvent plus gourmand en ressources. |

---

## 4. Objectifs Fonctionnels

L'implémentation de cette solution nous permet de :

* **Centraliser** : tous les journaux pour éviter la connexion individuelle sur chaque machine.
* **Corréler les événements** : Faire le lien entre une erreur réseau et une panne applicative.
* **Investigation (Forensics)** : Rechercher l'origine d'un incident passé avec précision.
* **Réactivité** : Déclencher des alertes sur des mots-clés critiques (ex: "Unauthorized", "Critical").

