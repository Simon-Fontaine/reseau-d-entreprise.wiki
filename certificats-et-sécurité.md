# Certificats
Nous utilisons un certificat par zone

### Certificat Zone Extranet

- Usage : Sécurise les accès externes pour les invités, les partenaires ou les clients.
- Certification : Émis par Let's Encrypt. Cette certification publique garantit une reconnaissance immédiate par tous les navigateurs sans alerte de sécurité.

### Certificat Zone Intranet

- Usage : Sécurise les communications internes entre le personnel et les serveurs locaux.
- Certification : Émis par Let's Encrypt. L'utilisation d'une autorité publique permet de bénéficier d'une validation officielle et d'éviter la gestion complexe d'une autorité de certification (CA) interne tout en supprimant les avertissements de sécurité sur les postes de travail.

# Sécurité

Ce point décrit l'ensemble de sécurité mis sur les appareils

Les équipements réseau sont sécurisés via l’utilisation du protocole SSH, garantissant le chiffrement des communications et l’authentification des utilisateurs. Le protocole Telnet est désactivé afin d’éviter toute transmission de données en clair.

L’accès distant repose sur des comptes utilisateurs locaux avec mots de passe chiffrés, ainsi que sur la protection du mode privilégié. Seule la version 2 de SSH est autorisée, offrant un niveau de sécurité renforcé.