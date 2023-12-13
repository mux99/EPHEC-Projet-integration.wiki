## Pré-déploiement :
La première étape avant d'envoyer les nouvelles fonctionnalités sur le serveur est de vérifier que les anciennes fonctionnent toujours. C'est pourquoi on est parti sur des GitHub-Actions qui se lancent à chaque fois que quelqu'un créé une Pull Request ou la met à jour et une fois qu'une Pull Request est mergée dans la branche principale. 
Cette deuxième est cruciale afin de s'assurer, car le rebase/merge peut modifier du code existant approuvé par un développeur.

Les GitHub-Actions consistent à un lancement de tous les tests qui est possible via la commande `npm run test`. Cette commande va lancer à la suite les tests End-2-End et les tests unitaires.

## Déploiement :
Actuellement, il n'y a pas de déploiement automatiser, cependant, il est très facilité.
Le serveur possède un repository local du repo distant, ce qui lui permet de simplement faire un `git pull` suivi d'un `docker-compose up -d` pour avoir les mise-à-jours et les appliquer.

## Services :
Le serveur est composé, actuellement, de 2 containers Docker. Le premier représente le [service web](https://github.com/mux99/pocket-bot/blob/main/services/web/Dockerfile) et le second la [base de données Postgres](https://github.com/mux99/pocket-bot/blob/main/services/database/Dockerfile).
Ces 2 containers sont orchestrés par un [Docker Compose](https://github.com/mux99/pocket-bot/blob/main/docker-compose.yml), ce qui leurs permet d'être dans un réseau privé Docker et donc de pouvoir communiquer à 2 sans passer par Internet. Cette communication privée nous permet rendre la base de données invisible à l'extérieure.

## Automatisation :
L'avantage du Docker Compose et que tout est lançable avec une seule commande et qu'il nous est facile de rendre le démarrage des services automatique de manière très simple. 
Il suffit juste de lier une tâche que lorsque le serveur démarre, la commande `docker-compose up -d` est lancée.