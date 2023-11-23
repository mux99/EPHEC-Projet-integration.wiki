# Analyse US perso

lien vers la US/TT : 
- https://github.com/users/mux99/projects/1?pane=issue&itemId=39645644

## description
Pour mener à bien notre projet de robotique, nous avions besoin de réaliser au plus vite un schéma électronique afin de bien saisir les composants nécessaires et leur disposition optimale.

Ce schéma nous permettra de visualiser le nombres de connections requises, pièces secondaires à prendre en compte (résistances, diodes et leds) ainsi que l'arrangement des pièces avant construction pour obtenir une idée de la manière de disposer ces derniers dans le châssis du robot.

Il permettra d'aider à la compréhension globale du circuit. Ainsi, n'importe qui pourra améliorer sa compréhension sur la structure, connectivité et interactions des composants. Un texte explicatif sera fourni sur les composants principaux pour comprendre à quoi servent chaque pins.

Ce sera notre guide au moment de l'assemblage et dans le futur.

Il aide à suivre le chemin qu'emprunte l'alimentation et signaux, permettant de diagnostiquer et résoudre des problèmes.

Toute personne désireuse de remplacer une pièce comprendra où la placer et à quoi la connecter.

Voila pourquoi il était primordial de s'occuper de cette US.

La réalisation de cette US a demandé : 
- Apprentissage du fonctionnement des composants et de leurs pins via les datasheet respectives
- Chercher et importer les bonnes librairies dans Eagle pour avoir une représentation des plus précises
- Calculer les valeurs des résistances pour fournir une protection suffisante sans diminuer la tension de manière excessive pour garder une différence de potentiel acceptable aux bornes des composants
- Placer les composants de manière optimale et connecter pour le bon usage, les pins des différents composants
- Coder en C++ pour vérifier que les composants réagissent correctement et que la connectivité soit bonne

## Critères d'acceptation

Pour valider cet US, il faudra : 
- valider le bon fonctionnement des composants en testant l'état haut/bas de chaque pins
- Placer les composants sur une breadbord, connecter un à un les différents composants à l'Arduino, les alimenter et vérifier que ces derniers communiquent correctement
- Fournir un code à l'Arduino pour qu'il soit capable de faire bouger les moteurs et servos
- S'assurer de la longévité du circuit en insérant des résistances de valeurs suffisantes et laisser le circuit sous tension pour s'assurer qu'aucun composant ne cèdent

## Implémentation

![electronique](https://github.com/mux99/PocketBot/assets/71373002/d9183529-01df-46a5-b2d3-cb244ba08187)

### L298N

Le L298N est un pilote de moteur à double pont en H. Le pont en H lui permet de contrôler avec précision la direction et la vitesse des moteurs.

Input 1 (IN1) et Input 2 (IN2) : Ces broches sont utilisées pour contrôler le sens de rotation du premier moteur. Appliquez un signal logique (0 ou 1) à ces broches pour déterminer la direction dans laquelle le moteur tourne.

Input 3 (IN3) et Input 4 (IN4) : Ces broches sont similaires à IN1 et IN2, mais elles sont utilisées pour contrôler le sens de rotation du deuxième moteur connecté au L298N.

Enable A (ENA) et Enable B (ENB) : Ces broches sont utilisées pour contrôler la vitesse des moteurs. En appliquant une tension analogique ou un signal PWM (modulation de largeur d'impulsion) à ces broches, vous régulez la vitesse des moteurs. Plus la tension ou le signal PWM est élevé, plus la vitesse du moteur sera grande.

Output 1 (OUT1), Output 2 (OUT2), Output 3 (OUT3) et Output 4 (OUT4) : Ces broches sont utilisées pour connecter les moteurs DC. Les moteurs sont connectés entre OUT1 et OUT2 pour le premier moteur, et entre OUT3 et OUT4 pour le deuxième moteur.

Vs (Supply Voltage) : Cette broche est utilisée pour connecter la source d'alimentation qui alimente les moteurs. 

GND (Ground) : Cette broche est la masse, qui doit être connectée à la masse de la source d'alimentation et à la masse du microcontrôleur.

Vsense : Cette broche est utilisée pour surveiller le courant circulant à travers les moteurs. Vous pouvez y connecter une résistance de détection de courant pour mesurer le courant moteur et protéger votre circuit contre une surcharge.

OUTEN : Cette broche est utilisée pour activer ou désactiver les sorties du L298N. Si vous appliquez une tension élevée (logique 1), les sorties sont activées. Si vous appliquez une tension basse (logique 0), les sorties sont désactivées.

Vs (Logic Supply Voltage) : Cette broche est utilisée pour fournir une tension d'alimentation.


Spécificités techniques:
Tension	5 V
Actifs	≤ 25W
Tension de commande	5V - 35V
Tension maximum:	46 V
Courant de sortie max par canal:	2 A
Tension minimum:	4.5 V



### Arduino nano A000005

L'Arduino Nano est une carte de développement basée sur un microcontrôleur qui appartient à la famille des cartes Arduino. Elle est largement utilisé dans de nombreux projets électroniques, des projets de robotique aux systèmes de contrôle de maison intelligente en passant par les projets d'automatisation

Vin (Voltage In) : Cette broche permet d'alimenter l'arduino.

5V : Cette broche fournit une tension de 5V, utilisée pour alimenter d'autres composants.

3.3V : Une sortie de 3,3V pour alimenter des composants à faible tension.

GND (Ground) : Broches de terre (0V) pour la connexion à la masse.

D2 à D13 : Broches d'entrée/sortie numériques utilisées pour lire ou écrire des signaux numériques.

D2, D3 : Ces broches peuvent être utilisées pour configurer des interruptions matérielles.

D0 (RX) : Broche de réception série (RX).

D1 (TX) : Broche de transmission série (TX).

A0 à A7 : Broches d'entrée analogique permettant de lire des valeurs analogiques allant de 0V à 5V.

RST (Reset) : Cette broche est utilisée pour réinitialiser la carte Arduino Nano.

DTR (Data Terminal Ready) : Utilisée pour la programmation de la carte via USB.

AREF (Analog Reference) : Broche de référence pour les entrées analogiques.

Spécificités techniques:
Tension d'entrée : 7-12 V recommandé. Courant CC par broche : 20 mA à 40 mA max.
Broches d'E/S numériques 22 (dont 6 PWM)
Sortie PWM 6
Consommation électrique 19 mA



### Capteur à effet hall

Le US5881LUA est un capteur de proximité magnétique utilisé pour détecter la présence d'un aimant permanent.

Vcc : Cette broche est l'alimentation d'entrée. Vous devez y connecter la tension d'alimentation nécessaire pour le fonctionnement du capteur. 

GND (Ground) : Cette broche est la masse, qui doit être connectée à la masse de la source d'alimentation ou du microcontrôleur pour établir une référence commune.

OUT (Output) : Cette broche est la sortie du capteur. Elle fournit un signal de sortie numérique en réponse à la détection d'un champ magnétique. Lorsqu'un champ magnétique est présent, la broche OUT passe d'un état logique bas (0) à un état logique haut (1) ou vice versa, en fonction de la polarité de l'aimant et de la configuration du capteur. (Certains capteurs passeront de l'état bas à l'état haut lorsqu'ils détectent le pôle nord de l'aimant, tandis que d'autres passeront à l'état haut lorsqu'ils détectent le pôle sud. )


Spécificités techniques :
Fonctionne avec une tension d'alimentation de 3,5 V à 24 V.

Connectez l'alimentation sur la broche 1 (à gauche), la masse/GND sur la broche 2 (au milieu) et enfin, une résistance Pull-up de 10K Ohms de la broche 3 à l'alimentation.

Ensuite, surveillez la tension sur la broche 3, lorsque le pôle SUD d'un aimant passe près de l'avant du capteur, la broche 3 passe à 0 V. Sinon, la tension est celle imposée par la résistance de pull up (donc celle de l'alimentation). fournir).





### SERVO SG5010

Bleu (ou Blanc) - Fil de signal (Signal) : Ce fil est utilisé pour contrôler la position du servo. Vous connectez généralement ce fil à une broche PWM (Modulation de Largeur d'Impulsion) de votre microcontrôleur (comme un Arduino) pour envoyer des signaux de commande qui déterminent la position du servo.

Rouge (ou Jaune) - Fil d'alimentation (Power) : Ce fil est connecté à la tension d'alimentation. La plupart des servos SG5010 fonctionnent avec une tension d'alimentation de 4,8 V à 6 V, bien que certains modèles puissent supporter une plage plus large. Vous devez fournir la tension adéquate pour alimenter le servo.

Marron (ou Noir) - Fil de masse (Ground) : Ce fil est connecté à la masse du système, établissant une référence commune pour le servo et le microcontrôleur ou la source d'alimentation.

Lorsque vous contrôlez un servo SG5010, vous émettez des signaux PWM sur le fil de signal pour définir la position souhaitée du servo. La plage typique des signaux PWM pour les servos est de 1000 µs à 2000 µs, où 1000 µs correspond à une position extrême, 1500 µs à la position médiane, et 2000 µs à l'autre position extrême. Vous pouvez adapter ces valeurs en fonction de vos besoins spécifiques.

Assurez-vous de consulter la documentation du servo SG5010 que vous utilisez, car les couleurs des fils peuvent varier d'un fabricant à l'autre. Il est également essentiel de veiller à ce que la tension d'alimentation soit compatible avec les spécifications du servo pour un fonctionnement sûr et fiable.

Torque: 8kg/cm at 4.8v, 11kg/cm at 6v !!!
Voltage: 3.5v to 8.4v



### HC-05 RS 232

Le HC-05 est un module Bluetooth couramment utilisé pour établir une communication sans fil avec des dispositifs tels que des microcontrôleurs, des smartphones, des ordinateurs.

Vcc (ou 5V) : Cette broche est utilisée pour alimenter le module HC-05.

GND (Ground) : Cette broche est la masse, qui doit être connectée à la masse de la source d'alimentation ou du microcontrôleur.

TXD (Transmit Data) : Cette broche est utilisée pour transmettre des données depuis le HC-05 vers un autre dispositif. Vous pouvez la connecter à la broche RX (Receive) d'un microcontrôleur ou d'un autre dispositif pour recevoir les données émises par le HC-05.

RXD (Receive Data) : Cette broche est utilisée pour recevoir des données depuis un autre dispositif vers le HC-05. Vous pouvez la connecter à la broche TX (Transmit) d'un microcontrôleur ou d'un autre dispositif pour transmettre des données au HC-05.

STATE (ou KEY) : Cette broche peut être utilisée pour mettre le module HC-05 en mode de commande ou pour lire son état. La façon dont cette broche est utilisée dépend de la configuration du module (AT ou opération normale). Si vous connectez brièvement la broche "STATE" à la masse (GND) en utilisant un interrupteur ou un fil, le module HC-05 entre en mode de configuration, également connu sous le nom de mode AT. Dans ce mode, vous pouvez envoyer des commandes AT (commandes ASCII) au module via la liaison série (TX et RX) pour configurer ses paramètres, tels que le nom Bluetooth, le code d'accès, la vitesse de communication,

EN (Enable) : Cette broche est utilisée pour activer ou désactiver le module Bluetooth. En appliquant un niveau logique haut (5 V) à cette broche, le module est activé, et en appliquant un niveau logique bas (0 V), le module est désactivé.

Sensibilité typique de ‐80 dBm.
Puissance de transmission RF jusqu'à +4 dBm.
Fonctionnement basse consommation 1,8 V, E/S 3,3 à 5 V.

## code de test

Voici le code qui a permis de tester la connectivité entre les composants.
Si le schéma et le montage sont corrects, le code permet au moteur de tourner à une vitesse donné puis de faire une pause de 3 sec avant de recommencer à tourner

```
int motor1pin1 = 2;
int motor1pin2 = 3;

int motor2pin1 = 4;
int motor2pin2 = 8;

void setup() {
  pinMode(motor1pin1, OUTPUT);
  pinMode(motor1pin2, OUTPUT);
  pinMode(motor2pin1, OUTPUT);
  pinMode(motor2pin2, OUTPUT);

  pinMode(9,   OUTPUT); 
  pinMode(10, OUTPUT);
}

void loop() {

  analogWrite(9, 150); //ENA   pin
  analogWrite(10, 150); //ENB pin
  
  digitalWrite(motor1pin1, LOW);
  digitalWrite(motor1pin2, HIGH);

  digitalWrite(motor2pin1, LOW);
  digitalWrite(motor2pin2, HIGH);
  delay(3000);

  digitalWrite(motor1pin1, HIGH);
  digitalWrite(motor1pin2, LOW);

  digitalWrite(motor2pin1, HIGH);
  digitalWrite(motor2pin2, LOW);
  delay(3000);
}

```


## Lien vers la vidéo explicative

https://ephec-my.sharepoint.com/:v:/g/personal/he124902_students_ephec_be/EXZP4ReHd4VPvfspdMr3JdEBG8wFZaleWnXtteJmp5nWwg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=7a2CLR
