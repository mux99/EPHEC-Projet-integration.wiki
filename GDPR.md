### Collecte de Données
Nous collectons des informations limitées quand on créer un utilisateur, comme le nom d'utilisateur et le mot de passe. Cela contribue à respecter le principe de minimisation des données du GDPR en ne collectant que les informations nécessaires au fonctionnement de l'application.
De plus l'utilisateur peut logiquement changer de mot de passe depuis l'interface web.

### Droits des Utilisateurs
Le projet intègre un mécanisme de suppression de compte utilisateur, cependant, cette suppression est faite sous la forme d'un "soft delete". Ce choix est justifié par l'importance et surtout le fait de devoir conserver l'historique des parties pour les autres utilisateurs, tout en respectant le droit à l'oubli pour le propriétaire du compte (les utilisateurs peuvent tout de même demander la suppression de leurs données personnelles).

### Sécurité des Données
La sécurité des données est prise en compte avec l'utilisation d'Argon2 pour le hachage sécurisé des mots de passe et d'autres mécanismes de sécurité. Ça contribue du coup à garantir que les informations sensibles des utilisateurs sont stockées de manière sécurisée dans la base de données.

### Durée de Conservation des Données
Les sessions utilisateur ont une durée de vie définie (7 jours) et les données de session expirées sont supprimées de la base de données ce qui correspond avec le principe de limitation de la conservation des données.

### Confidentialité de la gestion des Demandes d'Amis
Le projet prend en charge la gestion des demandes d'amis avec les tables `friend_requests` et `friends`. Les demandes d'amis non confirmées sont stockées de manière confidentielle jusqu'à leur confirmation par l'utilisateur. Les amis confirmés sont stockés de manière sécurisée dans la table `friends`.

### Affichage de la Dernière Mise à Jour (Transparence)
La dernière mise à jour de l'application web est/sera présente explicitement dans le site afin que l'utilisateur ait accès à cette information.