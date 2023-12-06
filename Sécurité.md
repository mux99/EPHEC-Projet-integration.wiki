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
Un document expliquant la mise en place de la sécurité doit être fourni et joint au wiki, reprenant :
--
* Analyse de sécurité, quels sont les risques, les contre-mesures, quels éléments à sécuriser, code, serveur, logicielle, DB, autres…
* Résultats et interprétation des analyses de sécurité avec des outils adéquats.
Un diagramme de flux de données est attendu
Discuter de votre projet avec Mr Schalkwijk pour définir ce qui est attendu.

Un système qui permet d'anonymiser les données lorsqu'un utilisateur veut "supprimer" son compte a été implémenté. (https://github.com/mux99/pocket-bot/pull/32). Dans ce cas, les données ne sont pas réellement supprimer.
Cela a été fait dans le cas où une purge de la base de données doit être faite ou que l'on veut, supprimer pour de bon un utilisateur de la base de données.