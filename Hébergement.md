## Choix de l'hébergement

Pour le projet PocketBot, des services d'hébergement potentiels tels que Google Cloud, AWS ou Azure pourraient être appropriés. Ces plateformes offrent la flexibilité pour une installation manuelle sur des machines virtuelles et présentent des structures tarifaires raisonnables basées sur le trafic de données.

Cependant, en tenant compte du statut du client, notre approche initiale penche vers une voie plus simplifiée. Plutôt que d'opter pour les services cloud conventionnels, la stratégie de déploiement repose sur l'utilisation de Docker car le client ne souhaite pas héberger cela en ligne très longtemps. Bien que ce choix puisse limiter la scalabilité, il se révèle rentable et adaptable pour peaufiner l'application dans des scénarios du monde réel.

En regardant vers l'avenir, les trois principaux fournisseurs de services cloud - Google Cloud, AWS et Azure - restent des candidats solides pour un déploiement ultérieur. Ces services fournissent des fonctionnalités de sécurité essentielles et des fonctionnalités de sauvegarde, même si obtenir des informations précises sur les tarifs peut représenter un défi.

### prérequis
Compte Digital Ocean :
Assurez-vous d'avoir un compte Digital Ocean. Si ce n'est pas le cas, vous devrez en créer un.

Installation de Docker :
Avant de commencer, assurez-vous d'avoir Docker installé sur votre machine locale. Vous pouvez le faire en suivant les instructions sur le site officiel de Docker.

Fichiers Docker Compose :
Préparez les fichiers Docker Compose nécessaires pour décrire vos services, notamment le conteneur de votre application web et le conteneur de la base de données.

### Installation

1. Installer Apache2 :
L'installation d'Apache2 est essentielle pour servir de serveur web à PocketBot. Apache2, un serveur web largement utilisé et robuste, prendra en charge les requêtes HTTP et servira l'application PocketBot.

2. Configurer le Virtual Host Apache :
Créez un nouveau fichier de configuration de virtual host pour PocketBot. Cette étape consiste à spécifier des paramètres tels que DocumentRoot, ServerName et toute autre configuration spécifique nécessaire au bon fonctionnement de l'application.

3. Activer le Site :
Après avoir configuré le virtual host, il doit être activé pour indiquer à Apache de servir l'application PocketBot. La commande a2ensite est utilisée pour activer le virtual host.

4. Installer Certbot pour SSL :
L'installation de Certbot est cruciale pour sécuriser la communication entre les utilisateurs et l'application PocketBot. Certbot est utilisé pour obtenir des certificats SSL/TLS de Let's Encrypt, assurant un transfert de données chiffré.

5. Obtenir un Certificat SSL :
Exécutez Certbot pour obtenir un certificat SSL pour votre domaine PocketBot. Cette étape implique la validation de la propriété du domaine et la configuration nécessaire du SSL dans Apache.

6. Redémarrer Apache : 
Après avoir apporté des modifications à la configuration d'Apache et obtenu le certificat SSL, il est important de redémarrer le service Apache pour appliquer les nouveaux paramètres.

Configuration de la Base de Données avec MariaDB:

1. Installer MariaDB :
MariaDB est choisie comme système de gestion de base de données pour PocketBot en raison de sa fiabilité et de ses performances. L'installation de MariaDB fournit l'infrastructure pour stocker et récupérer des données.

2. Sécuriser l'Installation de MariaDB :
La sécurisation de l'installation de MariaDB implique la définition d'un mot de passe root et la mise en place de mesures de sécurité supplémentaires pour protéger la base de données contre l'accès non autorisé.

3. Créer une Base de Données et un Utilisateur :
La création d'une base de données dédiée et d'un utilisateur pour PocketBot est nécessaire. Cette étape implique la définition d'une base de données pour stocker les données de PocketBot et la création d'un utilisateur avec des privilèges spécifiques pour accéder et gérer cette base de données.

4. Configurer PocketBot avec MariaDB :
L'application PocketBot doit être configurée pour utiliser la base de données MariaDB. Cela implique la mise à jour de la configuration de PocketBot avec le nom de la base de données, les informations d'identification de l'utilisateur et tout autre détail pertinent. La personnalisation de ces configurations est recommandée en fonction des préférences et des besoins individuels.