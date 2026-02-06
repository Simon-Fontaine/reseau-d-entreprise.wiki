## 1) Objectifs de la journée

L’objectif de la journée était de corriger et finaliser les règles sur pfSense afin d’obtenir un filtrage cohérent et fonctionnel. Nous devions également terminer la partie Active Directory, mettre en place Graylog pour le monitoring, et déployer le script d’automatisation prévu. En parallèle, la réalisation de la documentation devait avancer, tout comme la mise en place du proxy pour l’exposition des services.

## 2) Travaux réalisés

Au moment de la réunion, l’Active Directory a été configuré et finalisé dans ses grandes lignes, mais il reste encore à mettre en place le partage de fichiers ainsi que le script. Nous avons ajouté un troisième nœud Proxmox afin de pouvoir constituer des clusters. Le site web a été terminé. Le monitoring n’a pas pu être réalisé, car nous avons dû prioriser la résolution de problèmes plus critiques. La configuration TrueNAS liée à l’Active Directory a été finalisée. La documentation a été rédigée pour l’AD, et seulement partiellement pour la partie monitoring. Enfin, des certificats de zones ont été mis en place.

## 3) Choix techniques et évolutions notables

Pour le monitoring, nous nous orientons vers Graylog. Pour le stockage et les besoins associés à l’Active Directory, nous avons retenu TrueNAS comme solution principale.

## 4) Livrables produits / mis à jour (avec emplacement)

La documentation Active Directory a été créée et est disponible à l’adresse suivante : https://github.com/Simon-Fontaine/reseau-d-entreprise/wiki/AD-Documentation.

## 5) Points de vigilance / incidents rencontrés

Nous avons rencontré des problèmes de connexion au contrôleur de domaine **DC-01**, ce qui a nécessité une réinstallation complète du contrôleur afin de rétablir une situation saine. Malgré ces difficultés techniques, un team building a eu un impact positif et a permis de ressouder l’équipe, ce qui a facilité la coordination pour la suite.