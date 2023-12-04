# Sécurité du robot
## Arès d'urgence
en cas de déconnexion entre le robot la télécommande, le robot va immédiatement arrêter ses moteurs. cela permet au robot de s'arrêter si il sort du champ de la connexion ou si celle ci est juste perdue. les bras en revanche ne bougent pas, cela permet d'éviter qu'ils ne bougent sans que le pilote puisse les voir.

## Protection de charge
l'un des aspect de sécurité les plus important avec une robot de ce genre, est la gestion de la batterie. en effet les cellules LiPo que nous utilisons peuvent faire courir des risques d'incendie si elles ne sont pas gérée correctement. Plusieurs point sont a prendre en compte.
- sur-charge, si lors de la charge, un courant est appliqué aux bornes de la batterie alors qu'elle est chargée
- sur-décharge, si lors de l'utilisation le voltage effectif de la batterie décent trop bas, elle peut être endommagée
- courant excessif, si le circuit connecté utilise trop de courant (impossible dans notre cas)
- charge et décharge concourante, on ne peut pas utiliser la batterie en même temps que la charge.
- charge équilibrée, pour charger la batterie il est important d'équilibrer les 3cellules qui la compose pour que leurs niveau de charge soie équivalant (elle ne se déchargent pas aux même rythme)

pour palier a ces problèmes deux circuit ont été rajouté:
- un circuit de protection de la batterie [BMS 3s 12v] qui gère tout les aspect de la charge et de la décharge
- un relay [HK 19F 12v] qui empêche le robot de recevoir du courant si la charge est en cour

# Sécurité de l'application web
Un document expliquant la mise en place de la sécurité doit être fourni et joint au wiki, reprenant :
--
* Analyse de sécurité, quels sont les risques, les contre-mesures, quels éléments à sécuriser, code, serveur, logicielle, DB, autres…
* Résultats et interprétation des analyses de sécurité avec des outils adéquats.
Un diagramme de flux de données est attendu
Discuter de votre projet avec Mr Schalkwijk pour définir ce qui est attendu.