On peut se connecter a au proxmox avec l'ip 10.0.10.100:8006

Notre DC-01 est dans la DMZ en read only et notre DC-02 est trusted

## LDAP

1. L'Utilisateur tape une adresse.
2. Le Reverse Proxy reçoit la requête, gère le HTTPS et redirige vers l'application.
3. L'interface demande au LDAP : "Est-ce que cet utilisateur a le bon mot de passe ?".
4. Ensuite tout est envoyé vers **Graylog** pour la surveillance.

---
### LDAP (L'Annuaire)

- **Rôle :** Centraliser les utilisateurs et leurs droits.
- **Outil phare :** Active Directory.
- **Vocabulaire :** L'identifiant complet (le chemin).
- Unité organisationnelle : Un dossier.
- **Point clé :** Un seul mot de passe pour tous les services de l'entreprise.
- **But :** l'identification, si elle tombe, personne ne peut se connecter( login impossible).



---

# Configuration du AD
## Création du premier AD
<img alt="image" src="https://github.com/user-attachments/assets/c7a6a7d7-3369-43ac-9ba2-26cbb8835d07" />

Installation du DNS et de l'active directory domain service
<img alt="image" src="https://github.com/user-attachments/assets/56137493-d4be-46d7-99cc-368e9ac5b62f" />

Configuration pour la promotion du serveur en tant que domain controller
<img alt="image" src="https://github.com/user-attachments/assets/95df26fd-991e-4d30-a702-b644ae5fffc8" />

Creation de l'OU
<img alt="Capture d&#39;écran 2026-02-04 094610" src="https://github.com/user-attachments/assets/71b00bee-e4bd-44e3-8362-40f2f3fa97a4" />

Création de staff dans l'Unité Organisationnelle , l'OU sert a faire des conteneurs logique
<img alt="image" src="https://github.com/user-attachments/assets/bd1fecfc-a123-42c8-8ee6-c5d0cf7ab0ed" />

Création de groupe, ils servent à gérer les droits
<img alt="image" src="https://github.com/user-attachments/assets/7c02282f-5eb6-4bae-9322-38fcdb4456d3" />

Ajout de l'user Simon fontaine dans le groupe web
<img alt="image" src="https://github.com/user-attachments/assets/454918aa-2874-43b6-97f1-77da2b30ba81" />

Pour les dossiers partagés, on ajoute dans properties => security le groupe qui correspond au dossier, ici Web et on supprime le groupe Users
<img alt="image" src="https://github.com/user-attachments/assets/1158a49e-1fde-4f65-8a7f-8d72f9fa1a3e" />

Pour faire un cluster avec 2 Active Directory il faut avoir également ADDS (active directory domain services) sur le DC02

Une fois que les deux DC ont leur rôles ADDS, on peut avoir une configuration de multi controller de domain
<img alt="image" src="https://github.com/user-attachments/assets/c97f1733-223c-4a4b-aa6b-33dcca001231" />

Voici les deux serveurs DC
<img alt="image" src="https://github.com/user-attachments/assets/89a542ff-67b6-406e-8fd8-02d8160f7a6d" />

Ajout de pointeur dans le DNS de l'AD vers le TrueNas
<img alt="image" src="https://github.com/user-attachments/assets/57f81102-cc7b-463e-812e-d8f0695db1ac" />
<img alt="image" src="https://github.com/user-attachments/assets/2f307345-2e00-4b99-a41c-723f66496218" />

ceci est l'adresse du trueNas, et il y a tout les dossiers qui sont dispo en fonctions du groupes dans lequels on est, web peut accéder a web, direction peut acceder a tout, etc
<img alt="image" src="https://github.com/user-attachments/assets/f8c9b291-101f-423e-8b74-02188d59bb2b" />


**Droits d'Accès**

| Dossier              | Équipe Département     | Droits Département | Droits Direction | Droits IT |
|----------------------|------------------------|--------------------|------------------|-----------|
| **IT**               | GG_IT                 | Modification       | Lecture         | Total     |
| **Administratif**    | GG_Administratif      | Modification       | Lecture         | Total     |
| **Direction**        | GG_Direction          | Modification       | Modification    | Total     |
| **Secrétariat**      | GG_Secretariat        | Modification       | Lecture         | Total     |
| **Web**              | GG_Web                | Modification       | Lecture         | Total     |
| **Invités**          | GG_Invites            | Lecture            | -               | Total     |
| **Commun**           | Tous (Domain Users)   | Modification       | Modification    | Total     |

**Règles principales :**
- Chaque département ne voit que son dossier + Commun
- Direction lit tous les dossiers 
- IT gère tout
- Home directory personnel par utilisateur (sauf invités)

**Accès :** `\\10.0.20.51\IT_Doc$` ou `\\10.0.20.51\IT$` 

---

## Creation du deuxieme AD

<img alt="image" src="https://github.com/user-attachments/assets/c10015d2-79f7-4afa-9756-14c4b7d13091" />


---

## TrueNas
On voit que tous les dossiers ont été crée sur le trueNas et on voit qu'on peut acceder depuis l'ad
<img alt="image" src="https://github.com/user-attachments/assets/dfc73173-2eae-49dd-8646-dfdf0c4397e0" />

--- 

## Création du Script

<img alt="image" src="https://github.com/user-attachments/assets/f4ef3297-cbb7-4382-b5ba-7782dcc5be50" />






