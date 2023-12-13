# Sécurité du robot
## Arrêt d'urgence
En cas de déconnexion entre le robot et la télécommande, le robot va immédiatement cesser le fonctionnement de ses moteurs. Cela permet au robot de s'arrêter s'il sort du champ de la connexion ou si celle ci est juste perdue. Les bras ne bougent que lorsque le bouton de la télécommande est pressé, en ces de déconnexion, ceux-ci ne doivent pas posséder de formule d'arrêt car il n'existe aucun moyen pour eux de se mouvoir sans instruction.

## Protection de charge
l'un des aspect de sécurité les plus important avec un robot de ce genre, est la gestion de la batterie. En effet les cellules LiPo que nous utilisons peuvent faire courir des risques d'incendie si elles ne sont pas gérées correctement. Plusieurs points sont a prendre en compte.
- Surcharge : si lors de la charge, un courant est appliqué aux bornes de la batterie alors que cette dernière est à sa capacité maximale, elle se détériorera.
- Tension trop basse : si lors de l'utilisation le voltage effectif de la batterie descend trop bas, elle peut être endommagée.
- Courant excessif : si le circuit connecté utilise trop de courant (impossible dans notre cas), on risque la décharge et si rien n'est fait rapidement, la batterie peut mourir.
- charge et décharge concourante, on ne peut pas utiliser la batterie en même temps que la charge.
- charge équilibrée : pour charger la batterie il est important d'équilibrer les trois cellules qui la composent pour que leurs niveaux de charge soit équivalant (elles ne se déchargent pas au même rythme).

Pour palier à ces problèmes, deux circuits ont été ajoutés:
- Un circuit de protection de batterie [BMS 3s 12v] qui gère tout les aspects de la charge et de la décharge.
- Un relais [HK 19F 12v] qui empêche le robot de recevoir du courant si la charge est en cours.

# Sécurité de l'application web
## Sécurité Base de Données :
Comme dit à aux explications de l'[hébergement](https://github.com/mux99/pocket-bot/wiki/H%C3%A9bergement#installation), les services de l'application web sont divisés en containers Docker. Ce qui nous permet de rendre la base de données invisible à l'extérieure tout en gardant une communication (*privée, grâce à un réseau Docker*) avec le services du site.

## Stockage des mots de passe :
Les mots de passe sont stockés en base de données, mais pas en claire. Avant l'envoi dans la base de données, ils sont cryptés à l'aide de la librairie [argon2](https://www.npmjs.com/package//argon2).

De plus, les mots de passe ne sont pas simplement cryptés, un salage est utilisé lors de cette étape de hashage pour éviter l'utilisation de rainbow tables.

## Anonymisation des données :
Lorsqu'un utilisateur n'a plus envie de se trouver répertorié dans le site, il est totalement possible pour lui de se faire oublier tout en gardant (*pour les autres utilisateurs*) un historique de ses actions, mais de manière anonyme. Par exemple, les autres utilisateurs sauront qu'ils ont fait une partie avec un utilisateur à une telle date, mais ils ne sauront pas avec (*il sera marqué `utilisateur supprimé`*).

## API non-traditionnelle :
Il a été répété plusieurs fois que SvelteKit (*notre framework full stack*) nous permet de faire des échanges Backend/Frontend sans devoir implémenté une API (*voir [Backend⭢Frontend](https://github.com/mux99/pocket-bot/wiki/Analyse-application-Web#du-backend-vers-le-frontend) et [Frontend⭢Backend](https://github.com/mux99/pocket-bot/wiki/Analyse-application-Web#du-frontend-vers-le-backend)*). 

En réalité, il y a bien une API qui est implémentée (*sinon la communication Frontend/Backend ne serait pas possible*), mais par le framework et à la manière d'une boîte noire (*on a pas de contrôle sur sa route, par exemple*). Cette méthode non-traditionnelle permet de se protéger des personnes voulant s'attaquer à l'API, mais ne s'y connaissant pas assez sur Sveltekit.

## Injection SQL
Pour faire nos transactions à la base de données, nous n'utilisons pas d'ORM, mais la libraire [pg](https://www.npmjs.com/package/pg) qui permet de faire directement des requêtes SQL. Le fait de faire des transactions en SQL directement (*au lieu de passer par un ORM*) pourrait représenter une faille de sécurité (*injection SQL*). Cependant, pg a une protection contre les injections SQL qui s'appelle les [requêtes paramètrées](https://node-postgres.com/features/queries#parameterized-query). 

En passant les entrées de l'utilisateurs par ces requêtes paramétrées (*au lieu de faire une requête en concaténant*), pg va vérifier si une injection SQL n'est pas tentée.

# Schéma de flux : 

![flux](https://github.com/mux99/pocket-bot/assets/67206102/011cfc6e-8935-4323-a35a-547f862f4940)
