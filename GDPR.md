### Collecte de Données
Nous collectons des informations limitées lors de la création d'un utilisateur, telles que le nom d'utilisateur. Nous ne stockons pas le mot de passe en clair, mais un hachage sécurisé généré par Argon2. Cela garantit que les informations sensibles des utilisateurs sont traitées de manière sécurisée. L'historique des parties est également considéré comme une partie intégrante des données utilisateur.

### Droits des Utilisateurs
Le projet intègre un mécanisme de suppression de compte utilisateur, cependant, cette suppression est faite sous la forme d'un "soft delete". Ce choix est justifié par l'importance et surtout le fait de devoir conserver l'historique des parties pour les autres utilisateurs, tout en respectant le droit à l'oubli pour le propriétaire du compte (les utilisateurs peuvent tout de même demander la suppression de leurs données personnelles).

### Sécurité des Données
La sécurité des données est prise en compte avec l'utilisation d'Argon2 pour le hachage sécurisé des mots de passe et d'autres mécanismes de sécurité. Ça contribue du coup à garantir que les informations sensibles des utilisateurs sont stockées de manière sécurisée dans la base de données.

### Confidentialité de la gestion des Demandes d'Amis
La gestion des demandes d'amis est effectuée de manière confidentielle. Les demandes non confirmées sont stockées de manière sécurisée jusqu'à leur confirmation par l'utilisateur. Il est à noter que la sécurité des amis confirmés est traitée de la même manière que le reste des données utilisateur, assurant une approche uniforme de la confidentialité.

### Affichage de la Dernière Mise à Jour (Transparence)
La dernière mise à jour de l'application web est/sera présente explicitement dans le site afin que l'utilisateur ait accès à cette information.

### Cookies
Le projet utilise des cookies pour gérer les sessions utilisateur, notamment l'UUID. Ces cookies sont configurés de manière sécurisée et ils sont automatiquement supprimés après 7 jours. 