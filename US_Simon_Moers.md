## Tâche technique
La Tâche technique concerne le développement de la mise en page de la télécommande pour contrôler un robot à l'aide de Svelte. Voici les détails de la User Story :

En tant que développeur, je dois créer la mise en page de la télécommande pour le contrôle du robot en utilisant Svelte. La page de contrôle doit inclure:

### les éléments suivants :

- Pourcentage de Batterie : Affichage du pourcentage de la batterie avec une icône de couleur en fonction du pourcentage.

-  Nombre de Vies : Affichage du nombre de vies restantes du robot en haut à gauche de la page.

- Joystick : Implémentation d'un joystick pour le déplacement du robot. Le joystick doit être visible et comporter une partie intérieure qui peut être déplacée jusqu'à l'extérieur du cercle extérieur. Si l'utilisateur clique et sort du cercle extérieur, tant qu'il n'a pas lâché le clic, le bouton intérieur du joystick reste sur le cercle extérieur.

- Bouton d'Actionnement des Bras : Création d'un bouton d'actionnement des bras du robot. Le bouton doit être d'une taille similaire au bouton extérieur du joystick.

### Critères d'Acceptation 

- Tous les éléments de la page sont présents.
- Le pourcentage de la batterie est affiché avec une icône de couleur appropriée, et le pourcentage est affiché à l'intérieur.
- Le nombre de vies restantes du robot est affiché en haut à gauche.
- Le joystick est visible et comporte une partie intérieure qui peut être déplacée jusqu'à l'extérieur du cercle extérieur.
- Le bouton d'actionnement des bras est visible et change de couleur au survol.
- La page est responsive pour les téléphones.

### Procédure :
1. Utiliser Svelte pour créer les composants nécessaires.
2. Mettre en place le rendu du pourcentage de la batterie avec une icône de couleur.
3. Afficher le nombre de vies restantes du robot.
4. Implémenter le joystick pour le déplacement.
5. Créer le bouton d'actionnement des bras.
6. Tester l'apparence de la télécommande pour s'assurer que tous les éléments sont correctement positionnés et stylisés.

## Fonctionnement Technique :

Le fonctionnement technique de la télécommande implique plusieurs composants Svelte et scripts JavaScript. Les principaux points sont les suivants :

1. Initialisation : Le script page.svelte s'occupe de l'initialisation des éléments de la page, tels que le joystick, le bouton d'action, la batterie, et les vies.

2. Mise à Jour : La mise à jour de la batterie et des vies est gérée par le script update.js. Il met à jour visuellement le pourcentage de la batterie et affiche les vies restantes.

3. Contrôle au Clavier : Le script key.js gère le contrôle du joystick à l'aide du clavier. Il détecte les touches enfoncées et relâchées pour déplacer le joystick.

4. Contrôle au Joystick : Le script joystick.js gère le déplacement du joystick à la souris. Il détecte les mouvements de la souris pour ajuster la position du joystick.

5. Configuration : Le fichier config.js contient les configurations telles que le pourcentage initial de la batterie, le nombre initial de vies, etc.

### Schéma des Fichiers :

src  
|  
+-- routes  
|   |  
|   +-- controller  
|       |  
|       +-- scripts  
|       |   |  
|       |   +-- joystick.js  
|       |   +-- key.js  
|       |   +-- update.js  
|       |  
|       +-- config.js  
|       +-- page.svelte  
|  
+-- App.svelte  
+-- main.js  

Dans ce schéma, le dossier controller regroupe tous les fichiers spécifiques à la télécommande, y compris les scripts et la configuration. Le composant principal est page.svelte, et l'application est lancée depuis main.js.


### liens

