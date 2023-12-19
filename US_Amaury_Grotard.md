# Préambule
Cette US reprend l'entièreté de l'implémentation du panneau administrateur, qui fonctionne en quinconce avec l'ajout de la PR #10. Le panneau n'est accessible qu'aux possesseurs du rôle 'admin', et est divisé en trois modules.

Cette US est considérée validée si le panneau offre une gestion complète des utilisateurs, des parties, et permet efficacement de désactiver ou activer des parties du site.

# Users
Ce module permet le visionnage, la modification et la suppression des utilisateurs.

## Liste d'utilisateurs
La page principale liste tous les utilisateurs dont le champs `deleted` est `false`. On y voit chaque utilisateur avec son ID, son nom d'utilisateur et ses rôles, ainsi qu'un bouton pour voir ses informations et les éditer.

## Utilisateur spécifique
Une page permet de visionner les données d'un utilisateur spécifique. C'est sur cette page aussi que l'on procède aux modifications de ses données et à la suppression. Un utilisateur n'est jamais réellement supprimé, cependant il est anonymisé.

# Parts
Ce module gère le visionnage, la modification et la suppression des parties.

## Liste de parties
La page principale liste toutes les parties dont le champs `deleted` est `false`. On y voit chaque partie avec son ID, son gagnant et son perdant, ainsi qu'un bouton pour voir ses informations et les éditer.

## Partie spécifique
Une page permet de visionner les données d'une partie spécifique. C'est sur cette page aussi que l'on procède aux modifications de ses données et à la suppression. Une partie n'est jamais réellement supprimée.

# Modules
Ce module permet le visionnage et l'activation ou désactivation des modules du site.

## Qu'est ce qu'un module?
Un module est une fonctionnalité du site, sous forme de page. Par exemple, la page d'enregistrement, ou encore la page de connexion, sont tous deux des modules.

## Intérêt du contrôle?
Pouvoir activer ou désactiver une partie du site est très pratique, permettant de mettre en maintenance les morceaux problématiques sans couper le site en entier.

## Page des modules
La page des modules montre la liste des modules, avec certains ayant des sous-modules. Chaque module a une description et un coche. En changeant un coche, la partie du site est désactivée, ou à l'inverse, réactivée.

# Critères d'acceptation
L'US est considérée complète si : 
* Un utilisateur peut être visionné ;
* Un utilisateur peut être modifié ;
* Un utilisateur peut être supprimé ;
* Une partie peut être visionnée ;
* Une partie peut être modifiée ;
* Une partie peut être supprimée ;
* Un module peut être activé et désactivé ;