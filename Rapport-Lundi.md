## 1) Objectif de la journée
Consolider le cadrage du projet (charte) et figer une première version exploitable de l'architecture réseau
Avancer l'infrastructure de virtualisation (Proxmox) et les composants réseau (switch/routeur, VPN)
Progresser sur le volet applicatif web
Stabiliser la connectivité Internet (résolution d'un problème d'IP publique instable)
## 2) Travaux réalisés 
Charte du projet finalisée
Schéma réseau réalisé (première version)
Proxmox : configuration bien avancée (mise en place de l'environnement de virtualisation et préparation des éléments nécessaires au déploiement des services)
Web : avancement fonctionnel (progression du développement/structuration du composant web du projet)
Equipements réseau : configuration des switch(es) et du routeur (paramètrage appliqué et aligné sur le schéma réseau)
VPN : mis en place (service opérationnel pour l'accès distant sécurisé selon les besoins du projet)
Incident/fiabilisation : réglage du problème d'IP publique qui "saute" (actions correctives effectuées pour stabiliser l'accès extérieur)
## 3) Choix techniques et évolutions notables
Architecture : la topologie réseau et la séparation des rôles (accès, routage, services virtualisés) ont été formalisées dans le schéma, servant de référence pour les configurations réalisées sur routeur/switch
Accès distant : le choix de mettre en place le VPN dès maintenant permet de sécuriser l'administration et d'éviter des manipulations "en clair" pendant la suite du déploiement
Stabilité Internet : la correction liée à l'IP publique vise à réduire les interruptions de service (accès externe/VPN/tests) et à fiabiliser les prochaines étapes
## 4) Livrables produits / mis à jour (avec emplacement)

Charte :
[charte.pdf](https://github.com/user-attachments/files/25040678/charteGroupeA.pdf)


Schéma réseau physique: 
<img width="1086" height="713" alt="Capture d’écran du 2026-02-03 10-08-27" src="https://github.com/user-attachments/assets/17d28fcc-f1d2-4af8-bf54-8e3bb3a07750" />

Schéma réseau logique: 

<img width="712" height="620" alt="Capture d’écran du 2026-02-03 10-09-46" src="https://github.com/user-attachments/assets/0730de07-993c-4e16-b6ba-b15cdf320aa8" />

Notes de configuration (switch/routeur/VPN/Proxmox): 
[config]

## 5) Points de vigilance / incidents rencontrés
IP publique instable ("qui saute") : problème identifié reste à corriger.
