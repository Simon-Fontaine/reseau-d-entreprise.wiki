## 1) Objectif de la journée

- Mise en place de graylog
- Finir le script et AD
- Finir la documentation
- Sécurité
- Configurer pfsense avec les bonnes regles firewall


## 2) Travaux réalisés 

- Mise en place de graylog compliqué, on va peut-etre passé sur zabbix
- Documentation web reverse proxy 
- TrueNas Configuré totalement
- Abandon du script pour manque de temps suite a des problèmes rencontré dans le AD

## 3) Choix techniques et évolutions notables

- Utilisation de graylog, mis en place mais il ne log pas

## 4) Livrables produits / mis à jour (avec emplacement)

- Création de la documentation Active Directory :  
  [Documentation Active Directory](https://github.com/Simon-Fontaine/reseau-d-entreprise/wiki/AD-Documentation)
- Création de la documentation Web et Reverse proxy :  
  [Documentation Reverse proxy et Web](https://github.com/Simon-Fontaine/reseau-d-entreprise/wiki/Web-Reverse-Proxy)
- Création de la documentation monitoring :  
  [Documentation Monitoring](https://github.com/Simon-Fontaine/reseau-d-entreprise/wiki/Monitoring-Documentation)

## 5) Points de vigilance / incidents rencontrés

- on a du passé le DC 01 en read-only et le mettre dans la dmz, et comme on l'a mit dans la dmz, la dmz ne pouvait pas communiquer avec le trust et comme le dc-02 était dans la dc01 on ne pouvait plus se connecter sur le dc-01