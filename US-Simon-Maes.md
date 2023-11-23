J'ai pris cette US, car je la trouvais plus intéressante au niveau des technologies utilisées, contrairement aux autres que j'ai faites qui étaient plus "*standards*".

## Description :
En tant qu'utilisateur connecté, je souhaite pouvoir proposer proposer une partie à un autre utilisateur sur base de son nom d'utilisateur afin de jouer au jeu du robot.

## Critères d'acceptation :
- L'utilisateur doit pouvoir rechercher un autre utilisateur sur base de son nom
- L'utilisateur doit être connecté pour pouvoir proposer une partie
- L'utilisateur ne peut proposer qu'un seul match à la fois
- L'utilisateur doit pouvoir annuler un match proposer
- L'utilisateur invité doit pouvoir voir toutes ses demandes de partie
- L'utilisateur invité doit pouvoir accepter ou refuser une demande de partie

## Taches techniques :
- Créer une table dans la base de données reprenant les demandes de partie
- Créer une route pour accéder à la page de demandes de partie
- Implémenter des SSE (*Server-Sent Events*) afin de de tenir informé l'utilisateur de l'état de son invitation

## Liens 
- [Backlog](https://github.com/users/mux99/projects/1/views/1?pane=issue&itemId=44779465)
- [Issue](https://github.com/mux99/pocket-bot/issues/25)
- [Pull Request](https://github.com/mux99/pocket-bot/pull/33)
- [Vidéo](https://ephec.sharepoint.com/:v:/r/sites/Projetdintgrationtudiants2023-G7-PocketBot/Documents%20partages/G7-PocketBot/Pr%C3%A9sentation%20US%20-%20MAES%20Simon.mp4?csf=1&web=1&e=ppSvP4)
- [Branche](https://github.com/mux99/pocket-bot/tree/feature/ask-part)
- [Clockify](https://app.clockify.me/shared/655ea73bdb535a414c992450) 
   Je n'ai pas réussi à partager le temps pour la tâche de l'US précisément, donc je partage le temps du sprint pendant lequel j'ai fait l'US. Je pourrai toujours montrer en présentiel le temps de l'US de manière plus précise.