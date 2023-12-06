Le robot et l’application web échangent des donnée par le biais d'une connexion Bluetooth en mode serial. Il nous faut donc déterminer quel sera notre protocole de communication sous format texte.

# Communication

![image](https://github.com/mux99/pocket-bot/assets/71373002/d7cc0aff-745f-4a12-be34-b31f74ba24ca)


## Besoin
Le robot doit pouvoir communiquer:
- Son niveau de charge [int]
- Son nombre de vie [int]
- S'il est retourné [bool] 

L'application doit communiquer:
- La vitesse de déplacement [int]
- La direction de mouvement [int]
- L'activation des bras [bool]

Il serait également important de pouvoir envoyer une information seule.

## Solution
Nous allons travailler avec une série de commandes suivie de leurs valeur, les commandes se suivent directement.

| code | valeurs [int] | description |
| --- | --- | --- |
| BAT | 0 -> 100 | niveau de charge de la batterie en pourcentage |
| LIV | 0 -> 3 | nombre de vie restantes |
| FLP | 0 -> 1 | 1 si le robot est retourné |
| | | |
| LFT | -100 -> 100 | vitesse moteur gauche |
| RGT | -100 -> 100 | vitesse moteur droit |
| ARM | 0 -> 1 | l'activation ou non des bras |

# Calcul de mouvements
## Déplacements
Le déplacement du robot se fait par la biais de deux moteurs (un par coté). Il faut donc varier la vitesse des deux moteurs pour obtenir l'angle de déplacement souhaité.

Si l'on part du principe que le joystick nous donne deux valeurs: `a: l'angle de direction` et `v: la vitesse du déplacement`. On considère également que l'angle 0° correspond à l'avant et 90° la gauche.

Nous utiliserons deux équations:
- `eq1: cos(aπ/90)*v`
- `eq2: cos((90+a)π/90)*v`

Ces fonctions ne peuvent pas être utilisées tout le temps, le tableau suivant décrit quelle valeur est à utiliser et dans quel cas.
| / | Left | Right |
| --- | --- | --- |
| 0°-90° | eq1 | 100 |
| 90°-180° | -100 | eq2 |
| 180°-270° | eq2 | -100 |
| 270°-360° | 100 | eq1 |

## Bras

# Niveau de charge
l'Arduino est relié à un pont diviseur de tension `R1=100Ω R2=220Ω` sur le port `A7`


# Protection de charge
