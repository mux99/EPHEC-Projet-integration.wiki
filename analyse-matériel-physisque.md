# problématique
comme expliqué dans la présentation générale du projet, nous devons construire 
 robot. Afin de faciliter les calculs, toutes les estimations de coût seront pour un seul robot. Les économie d'échelles permettrons donc de réduire certains coût lors de la réalisation. À noter que l'estimation pessimiste permet de se prémunir d'imprévus de fabrication.

À titre de rappel, le robot à réaliser doit pouvoir être contrôlé en Bluetooth, pouvoir se déplacer et possède un moyen de retourner l'adversaire ainsi que trois vies (émenté) détachable.

Afin de faciliter la vérification des scores chaque robot doit savoir s'il a perdu ou non par le biais de capteurs.

<details>
<summary>Il est également important de noter que tout le document qui suit base les besoins sur les premiers designs. [cliquez pour voir les plans]</summary>

![](https://cdn.discordapp.com/attachments/613049042230050816/1158803386930565170/914325c5-3529-4ff7-9192-772068ff275d.jpg?ex=651d9340&is=651c41c0&hm=3e5b7a575bc49b7a6def1d2efb953f2bb356f4b070bfe9befd0e4b76eb65a969&)
![](https://cdn.discordapp.com/attachments/613049042230050816/1158801542451830926/20231003_181758.jpg?ex=651d9189&is=651c4009&hm=f69ea093269c714d198b6c4e1f30ece680bbb53b227632c84ec01df00e338b33&)
![](https://cdn.discordapp.com/attachments/613049042230050816/1158801542812553226/20231003_181812.jpg?ex=651d9189&is=651c4009&hm=60e3f278706f31d3b00565dcdfc65535c3c9344c4ce0c0b4c8eb19636b366190&)
</details>

# besoins
voici la liste des pièces pour lesquels une réflexion individuelle est nécessaire:
- [x] moteur pour les déplacements
- [x] servo pour les bras
- [x] microcontrôleur
- [ ] batterie
- [ ] charge de la batterie
- [x] capteur magnétique
- [x] "accéléromètre"
- [ ] courroie pour les chenille
- [ ] électronique supplémentaire

# évaluation des options
## le microcontrôleur
dans les gammes de microcontrôleur, deux marques sont a comparer: Arduino et Raspberry
étant donné que les besoins calculatoires sont petit pour ce projet, nous allons nous orienter vers les gammes de petites tailles et à bas prix:

| critère | [Arduino Every](https://store.arduino.cc/collections/boards-modules/products/arduino-nano-every?_pos=1&_fid=bfeb70b6e&_ss=c) | [Arduino Nano](https://store.arduino.cc/collections/boards-modules/products/arduino-nano?_pos=8&_fid=bfeb70b6e&_ss=c) | [Arduino Micro](https://store.arduino.cc/collections/boards-modules/products/arduino-micro?_pos=9&_fid=bfeb70b6e&_ss=c) | [Raspberry PI Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) |
| --- | --- | --- | --- | --- |
| prix (officiels) | 12.5€ | 21.60€ | 21.60€ |  4.50€ |
| Voltage (IN) | 7-21V | 7-12V | 7-12V | 1.8–5.5V |
| PWM | 5 | 6 | 7 | 16 |
| UART | 1 | 1 | 1 | 1 |
| Analog IN | 8 | 8 | 12 | 3 |
| Digital IN | 21 | 22 | 20 | 26 |
| Clock | 20MHz | 16MHz | 16MHz | ~133 MHz |

par facilitée et par non envie de travailler avec micro python, nous pouvons utiliser n’importe lequel des Arduino, nous prendront donc le **micro** pour la versatilité de ses pins.

#### contexte sur les valeurs

<details><summary>Voltage</summary>
Le voltage en entrée en intéressant si on peut le faire coïncider avec celui de la batterie mais comme il est toujours possible d'utiliser un convertisseur on peut largement l'ignorer pour le moment.
</details>
<details><summary>PWM</summary>
PWM ou "pulse width modulation" est un type de signal qui va nous permettre de contrôler les servo, et certains types de moteurs. Par sécurité il nous en faut donc un minimum de 4 (il est possible que l'on n'en utilise que deux). 
</details>
<details><summary>UART</summary>
UART est l'un des standard de communication 'Serial'. Il est nécessaire pour connecter le module Bluetooth (1 suffit)
</details>
<details><summary>Analog IN & Digital IN</summary>
Ces deux types d'entrées seront utilisées pour la lecture des capteurs, il en faut 3 analogiques pour les capteur 'Hall' et plusieurs autres selon l’accéléromètre qui sera choisit.
</details>
<details><summary>Clock</summary>
La vitesse de l’horloge dicte la vitesse à laquelle le programme tourne et donc la fréquence maximale de contrôle du robot (fréquence d’horloge * un nombre entre 0 et 1) ici tant que la valeur est supérieure a 10KHz c'est suffisant.
</details>

## Capteurs
Lorsque il s'agit de capteurs, le moins cher possédant les caractéristiques requise fera parfaitement l'affaire. Amazon est donc tout indiqué pour trouver toutes sortes de composants.

### Capteur à effet hall
étant donné que le but de notre capteur est juste de détecter la présence ou non de magnétisme il n'est pas nécessaire d'une échelle analogique précise. Nous choisiront donc le [A3144](https://www.amazon.com.be/dp/B08HV8W3H3) **5.90€/10**.

Dans le cas ou celui ci ne conviendrait pas, le [SS495A](https://shop.mchobby.be/en/distance-proximity/808-senseur-effet-hall-us5881lua-extra-3232100008083.html) **4.03€** est sa version analogique.

### Accéléromètre
Il n'existe pas une très grande variété d'accéléromètre monté pour hobby PCB. nous nous dirigeront donc vers l'[ADXL345](https://www.amazon.com.be/dp/B07F8831KH) a **7.39€**. *nécessite un library tel que Adafruit pour fonctionner sur l’Arduino*

## Courroie
Le choix des courroies est complexe car il s’agit d'un élément autant esthétique que fonctionnel. Étant donné l’infinité de configuration possible, Il est important de commencer par le contexte des différentes variables.

![](https://www.pfeiferindustries.com/images/articles/HTD_Timing_Belt_Tooth_Profile.jpg) diagramme vient de [Pfeifer Industries](https://www.pfeiferindustries.com/timing-belt-tooth-profiles-and-pitches) un fabriquant de ce type de produit

comme décrit dans l'article (le lien Pfeifer) il existe un grand nombre de profils différents. Cependant, pour nos besoins, le profil n'est pas très important, le seul facteur est la facilitée de le reproduire pour la création des roues (imprimée en 3D)

une différence a faire dans l'achat de courroie est qu'il y a deux format: une boucle déjà formée ou un bande ouverte. le prix des boucles est bien plus élevé et ne permettent que certaines combinaisons de diamètre et de dents. nous allons donc commander une bande ouverte que nous fermerons nous même. en ce qui concerne la grande variété de formes de dents nous pouvons prendre n’importe le-quelle car nous désignons nos propres roues. nous choisiront donc [celle ci](https://www.ebay.com/itm/363536142042?var=632760557516) qui offre un prix raisonnable pour les quantités donc nous avons besoin. soit 2m de **HTD-5M** de **30mm** de largeur a **22,68€**

## moteurs

Le choix du moteur est crucial car il s’agit de la pièce directement responsable de la qualité du guidage. Pour que celle-ci soit le plus fun possible nous voulons que le robot puisse se déplacer et changer de direction rapidement. Pour cela, il nous faut un moteur capable d'endiguer l’inertie du robot. La valeur que l'on recherche est donc un haut torque ou couple. Il est également important que le moteur ne tourne pas trop vite (même ci il n'atteindra jamais la vitesse renseignée une fois monté au robot)

| critère | [MOT-GEARM-19:1](https://shop.mchobby.be/en/dc-motor/803-motor-12v-191-axis-6mm-d-37d-metal-gear-3232100008038.html) | [MOT-GEARM-50:1](https://shop.mchobby.be/en/dc-motor/805-motor-12v-501-axis-6mm-d-37d-metal-gear-3232100008052.html) | [MOT-GEARM-1:1-CPR64](https://shop.mchobby.be/en/dc-motor/1635-moteur-12v-11-axe-6mm-d-37d-encodeur-cpr64-3232100016354.html) | [MOT-GEARM-25:1-20D](https://shop.mchobby.be/en/dc-motor/1718-moteur-6v-251-axe-4mm-d-20d-engrenage-metal-3232100017184-pololu.html) |
| --- | --- | --- | --- | --- |
| Prix | 25.26€ | 25.26€ | 21.59€ | 21.95€ |
| Voltage | 12V | 12V | 12V | 6V |
| Torque (Kg-cm)| 5 | 12 | 0,5 | 1,9 |
| Ratio | 19:1 | 50:1 | 1:1 | 25:1 |
| Vitesse | 500 RPM | 200 RPM | 10.000 RPM | ? |
| Control | [L298N](https://wiki.mchobby.be/index.php?title=Pont-H_L298N) | [L298N](https://wiki.mchobby.be/index.php?title=Pont-H_L298N) | [L298N](https://wiki.mchobby.be/index.php?title=Pont-H_L298N) | DC |

edit: le moteur initialement choisit était le *MOT-GEARM-50:1* mais comme il n'est plus disponible nous nous sommes penché sur amazon pour un choix plus large, affin de trouver un moteur similaire. nous avons trouvé celui-[ci](https://www.amazon.com.be/dp/B0BQZ1W7VZ) pour **25.3€/2** il n'a pas de datasheet mais les info que nous avons trouvé montre que les specs sont très similaire.

<details><summary>Voltage</summary>
Le voltage nous indique le voltage de batterie dont nous auront besoin. Il est préférable de ne pas convertir le courant pour les moteurs car ils sont gourmand, cela créerais des pertes inutiles.
</details>
<details><summary>Torque</summary>
il s’agit de la force angulaire du moteur, comme le moteur actionne une roue et non pas un bras il n'y a pas de risque que le robot n'avance pas mais une valeur élevée permet de rapidement changer le robot de direction, ce qui augmente la finesse de contrôle.
</details>
<details><summary>Ratio</summary>
Les moteurs on tous une boite de réduction. c'est une série d'engrenage qui réduise la vitesse de rotation pour obtenir plus de force angulaire. 
</details>
<details><summary>Vitesse</summary>
La vitesse est exprimée en rpm ou rotation par minute comme dit plus haut, une valeur trop élevée est purement inutile
</details>
<details><summary>Control</summary>
le système de contrôle indique s'il faut un contrôleur de moteur ou juste un courant DC.
</details>

## servos

Le choix des servo est uniquement celui de la puissance (tempérée par le prix)

| critère | [SERVO-TP-SG90](https://shop.mchobby.be/en/servo-motor/64-micro-servo-tower-pro-sg90-sg92r-3232100000643.html) | [ SERVO-TP-SG5010](https://shop.mchobby.be/en/servo-motor/85-standard-servo-sg5010-3232100000858.html) | [SERVO-HD-DSM44](https://shop.mchobby.be/en/servo-motor/506-servo-standard-tower-pro-sg5010-3232100005068.html) | [SERVO-CONT-ROT-SG90](https://shop.mchobby.be/en/servo-motor/1388-continuous-rotation-micro-servo-motor-sg90-sizing-3232100013889.html) | [SERVO-MG90](https://shop.mchobby.be/en/servo-motor/1880-mg90-micro-servo-270-metal-analog-feedback-3232100018808-dfrobot.html) |
| --- | --- | --- | --- | --- | --- |
| Prix | 7.82€ | 13.70€ | 15.84€ | 9.08€ | 9.20€ |
| Torque (kg-cm) | 1.2 | 8 | 1.6 ou 1.2 | 1.2 | 1.3 ou 1.5 |
| vitesse Ang (sec/60°) | 0.12 | 0.11 | 0.07 ou 0.09 | ? | 0.12 ou 0.1 |
| Voltage | 4.8-6v | 3.5-8.4v | 4.8-6v | 4.8-6v | 4.8V-6V |
| Angle max | 0-180° | 0-180° | 0-90° | continuous | 0-270° |

edit: le *SERVO-TP-SG5010* que nous avons initialement choisit n'est pas non plus disponible, mais pour un prix similaire nous avons trouvé le [DS3218MG](https://www.amazon.com.be/dp/B08P3XCM2G) a **29,48€/2** il est plus pluissant (20Kg-cm), fonctionne également sur 5V et est continu en rotation.

<details><summary>vitesse angulaire</summary>
il s’agit de la vitesse de rotation du servo mais comme les servos ne font pas de tours complet (sauf exception) c'est mesurée en seconde / 60°, soit le temps nécessaire pour une rotation de 60°
</details>
<details><summary>angle max</summary>
l'angle max possible pour le servo toujours par ce qu'il ne peut pas faire de tours complet.
</details>

## Batterie
Pour des raisons évidente nous n'utiliseront pas de pilles AA standard, il nous faut donc une batterie rechargeable pour cela, le standard dans le domaine de la robotique c'est les batteries LiPo pour "Lithium polymer" le problème de ces batteries est leurs prix, l’alternative est une batterie lithium moins chère mais aussi moins de capacité pour un volume donné.

### Modèle
Le marché des batteries Lipo est celui de la concurrence vers une résistance interne minimale ce qui pousse les prix vers le haut. étant donné nos besoin nous pouvons nous contenter de batterie pas cher tant qu'elle réponde a nos besoins de voltage et de puissance.

![](https://cdn.discordapp.com/attachments/1081507557023170620/1164184359344017428/image.png?ex=65424a2c&is=652fd52c&hm=ab29c26625eb3df2cf0dd385901be14f09483652250c15cbff542c0c74cbe72b&)

Le consensus sur les batteries semble être que pour des application basique ou une utilisation non "pro" la plupart des marques se valent en termes de qualité. nous nous pencheront donc sur la marque Zeee car facile a trouver sur amazon et des prix très abordable par rapport a la concurrence. Affin d’éclaircir nos doutes quand a la fiabilité de la marque, un rapide tour sur [Reddit](https://www.reddit.com/r/rccars/comments/163uw1b/is_the_zeee_battery_any_good_what_are_the/) nous informe que pour nos besoin leurs produits sont un choix parfait. nous utiliseront donc celle-[ci](https://www.amazon.com.be/-/en/gp/product/B0C2CFR5K7) a **43.99€/2**.

### Charge
la charge d'une batterie est un élément délicat, il ne suffit pas de mettre 12V au bornes de la batterie pour la charger, elle vient avec un set de 4 cable prévu a set effet. Les batteries Lipo de 12V sont en fait de **11.1V** obtenu en mettant en série trois cellule de 3.7V les 4 cables vienne se connecter entre chaque cellule et au extrémité du pack. la raison est que lorsque l'on charge un batterie composée de plusieurs cellules, il faut les charger au même rythme. nous utilisons donc un circuit prévu a cet effetle [18650](https://www.amazon.com.be/dp/B096421BM1?psc=1&ref=ppx_yo2ov_dt_b_product_details) ferra très bien l'affaire. pour **6.99€**

## Composants supplémentaire
- [pont H](https://www.amazon.com.be/-/en/gp/product/B0BV79NX3B) permet le contrôle de deux moteur en PWM **9.99€/3**
- [receveur bluetoth](https://www.amazon.com.be/dp/B09PZFVW6F) **8.68€**
- [bouton power](https://www.amazon.com.be/dp/B07YCPLY1K) **7.60€**
- [PCB prototypage](https://www.amazon.com.be/dp/B09N28GWSV) **11.59€/kit complet**
- [transfo 12V ver 5V](https://www.amazon.com.be/dp/B00G890MIC) **8.32€**
- connecteur [XT60](https://www.amazon.com.be/dp/B08FJ3PG36) **9.92€/15**
- [barrel jack femelle](https://www.amazon.com.be/-/en/gp/product/B00WZ7W004) **3.50€/5**
- [chargeur 12V 3A](https://www.amazon.com.be/-/en/gp/product/B00WZ7W004) **11.98€**
- [insert M3](https://www.amazon.com.be/-/en/gp/product/B09ZPF48VK) **5.75€/50**
- [émants](https://www.amazon.com.be/-/en/gp/product/B00TACGA0I) **7.68€/20**


https://shop.mchobby.be/en/dc-motor/2283-12mm-hex-wheel-adapter-for-6mm-shaft-20mm-len-2-pack-3232100022836.html
