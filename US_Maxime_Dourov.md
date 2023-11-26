# Analyse US perso
[US dans le gestionnaire de tache](https://github.com/users/mux99/projects/1?pane=issue&itemId=44118118)
## description
pour que le robot puisse fonctionner il lui faut un code sur le micro processeur
le code gère tout les aspect du robot:
- la communication Bluetooth
- le comportement en cas de déconnexion
- le sens et la vitesse des moteurs
- l'angle des servos
- le relevé des capteur a effet hall
- la communication avec l'accéléromètre
- le relevé du niveau de batterie

## Pins
| nom | connection |
| --- | --- |
| TX | RX module Bluetooth |
| RX | TX module Bluetooth |
| A6 | Bluetooth State |
| D2 | moteur INT 1 |
| D3 | moteur INT 2 |
| D4 | moteur INT 3 |
| D8 | moteur INT 4 |
| D9 | moteur EN 1 |
| D10 | moteur EN 2 |
| D6 | Servo 1 |
| D7 | Servo 2 |
| A1 | Hall 1 |
| A2 | Hall 2 |
| A3 | Hall 3 |
| SDA | SDA acceleromètre |
| SCL | SCL acceleromètre |
| A7 | Pont diviseur Charge batterie |

### Bluetooth
sur la connection serial1, le pin 12 est a l'état haut si la connection est établie

### Servo
les servos peuvent être contrôlé par la library standard `servo.h`

### Accéléromètre
utilise le protocole SDA, SCL.
adresse est `0x53`
il faut paramétrer `0x2D` a la valeur `8`
pour obtenir la valeur souhaité, il faut écrire `0x36` puis faire une requête avec le paramètre `2`

### Moteur
les pin 5 à 8 contrôle le sens de rotation et les pins 9 et 10 donnent la vitesse de rotation (avec un signal PWM)

### Capteurs Hall
il sont connecté a des pins analogique au cas ou leurs voltage de sortie serait trop bas mais ils ce comportent bien de manière digitale. ils sont a l'état haut si ils détectent un champs magnétique.

 
## critères d'acceptation
étant donné la taille de cette "US" il y a deux phases

### 1.
- permettre la connection Bluetooth
- arrêter le robot en cas de déconnexion
- interpréter les commandes reçues et répondre ci besoin
### 2.
- gérer correctement les commandes ci dessous  

| code | valeurs [int] | description |
| --- | --- | --- |
| BAT | 0 -> 100 | niveau de charge de la batterie en pourcentage |
| LIV | 0 -> 3 | nombre de vie restantes |
| FLP | 0 -> 1 | 1 si le robot est retourné |
| | | |
| LFT | -100 -> 100 | vitesse moteur gauche |
| RGT | -100 -> 100 | vitesse moteur droit |
| ARM | 0 -> 1 | l'activation ou non des bras |

les commandes sont décrites [ici](https://github.com/mux99/pocket-bot/wiki/Contr%C3%B4le-du-robot)

## Vidéo
la vidéo sera en retard (Nov 22 au soir) car l’électronique nécessaire à faire la vidéo est temporairement avec un autre membre du groupe 
