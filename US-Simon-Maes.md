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