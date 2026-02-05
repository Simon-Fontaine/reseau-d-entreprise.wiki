Voici le rendu de notre site web de cours de langue

le site web sera hebérgé dans la dmz et accessible a l'ip 10.5.0.50

## Infrastructure et virtualisation

Le site web est entièrement conteneurisé. L’un pour la base de données et l’autre pour service web, ce qui permet une meilleure isolation des services et une gestion facilitée des déploiements.

## Sécurité
- Mise en place d'un login
- Utilisation de la librairie auth.js qui assure la création et la validation des tokens, ainsi que la sécurisation des sessions utilisateurs

## Architecture

Schéma de la base de données du site web
<img alt="image" src="https://github.com/user-attachments/assets/bc4dddf0-460c-4dc4-9974-0e59c7bdcac5" />

## Rendu du site: 

Il contient : 
- Une homepage
- Page login
- Le theme est modifiable en mode dark ou white
- Discussion entre formateurs et apprenant lié pour chaque cours
- Settings
- Differents cours
---
<img alt="image" src="https://github.com/user-attachments/assets/d329a566-d128-4fff-9947-9faefacf80e7" />
<img alt="image" src="https://github.com/user-attachments/assets/fa92b1c2-4734-4934-a988-e842b8cf4dc8" />
<img alt="image" src="https://github.com/user-attachments/assets/47022e62-edf5-4559-b7cc-22b19f2dc331" />
<img alt="image" src="https://github.com/user-attachments/assets/65956669-3558-4f1d-a459-f2dc01e7c2f5" />
<img alt="image" src="https://github.com/user-attachments/assets/ca84bea2-abd1-48ab-b6ab-44518e215849" />
<img alt="image" src="https://github.com/user-attachments/assets/0be6d2eb-0379-481b-b253-0255da2b3a94" />

---

## Architecture des Accès (Reverse Proxy)

Actuellement, l'infrastructure repose sur une séparation physique des flux via deux **Reverse Proxies** distincts, afin d'isoler les zones de confiance :

| Composant | Emplacement | Rôle |
| --- | --- | --- |
| **Reverse Proxy DMZ** | Zone Démilitarisée | Expose le site web externe et protège le serveur d'application des attaques directes depuis Internet. |
| **Reverse Proxy Interne** | LAN (Réseau local) | Centralise les accès au site interne (Intranet/Outils) et gère la terminaison SSL. |

### Note sur l'absence de Proxy

> **Situation actuelle :** L'implémentation d'un serveur proxy (pour les flux sortants du LAN vers Internet) n'a pas été réalisée dans cette phase par manque de temps.
> **Impact :** Les serveurs internes ont potentiellement un accès direct à Internet (ou aucun accès selon les règles de pare-feu), ce qui limite le contrôle granulaire sur les mises à jour et les exfiltrations de données.








