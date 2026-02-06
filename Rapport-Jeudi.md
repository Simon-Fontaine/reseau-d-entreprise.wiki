## 1) Objectifs de la journée

L’objectif de la journée était de mettre en place Graylog pour le monitoring/logging, de finaliser le script ainsi que la configuration Active Directory, et d’achever la documentation du projet. En parallèle, nous devions avancer sur les aspects sécurité et configurer pfSense avec les règles firewall correctes.

## 2) Travaux réalisés

La mise en place de Graylog s’est révélée plus compliquée que prévu, ce qui nous amène à envisager un basculement vers Zabbix si la solution reste instable ou trop coûteuse en temps. Nous avons toutefois avancé sur la documentation liée au Web et au reverse proxy. De plus, TrueNAS a été entièrement configuré. Enfin, le script prévu initialement a été abandonné par manque de temps, principalement à cause de problèmes rencontrés lors des manipulations et ajustements effectués sur l’Active Directory.

## 3) Choix techniques et évolutions notables

Le choix principal côté monitoring s’est porté sur Graylog, qui a bien été déployé, mais qui ne remonte pas encore les logs attendus. Ce point reste à investiguer avant de confirmer définitivement l’outil, d’où l’idée de considérer une alternative comme Zabbix.

## 4) Livrables produits / mis à jour (avec emplacement)

Trois pages de documentation ont été créées et/ou mises à jour. La documentation Active Directory est disponible à l’adresse suivante : https://github.com/Simon-Fontaine/reseau-d-entreprise/wiki/AD-Documentation. 

La documentation concernant le Web et le reverse proxy est accessible ici : https://github.com/Simon-Fontaine/reseau-d-entreprise/wiki/Web-Reverse-Proxy. 

Enfin, la documentation liée au monitoring se trouve à cette adresse : https://github.com/Simon-Fontaine/reseau-d-entreprise/wiki/Monitoring-Documentation.

## 5) Points de vigilance / incidents rencontrés

Nous avons dû passer DC-01 en mode read-only et le déplacer dans la DMZ. Cependant, une fois dans la DMZ, celle-ci ne pouvait pas communiquer avec le trust, ce qui a provoqué un blocage. Comme DC-02 dépendait de la situation de DC-01 (liaison/dépendance dans l’architecture), nous ne pouvions plus nous connecter à DC-01, ce qui a ralenti la progression sur la partie Active Directory.
