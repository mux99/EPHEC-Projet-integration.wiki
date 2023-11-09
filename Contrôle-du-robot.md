le robot et l’application web, échangent des donnée par le biais d'une connection Bluetooth en mode serial. Il nous faut donc déterminer quel sera notre protocole de communication sou format texte.

# comunication
## besoin
le robot doit pouvoir communiquer:
- son niveau de charge [int]
- son nombre de vie [int]
- si il est retourné ou pas [bool] 

l'app doit comuniquer:
- la vitesse de déplacement [int]
- la direction de mouvement [int]
- l'activation des bras [bool]

il serait également important de pouvoir envoyer une information seule

## solution
nous allons travailler avec une série de commandes suivie de leurs valeur, on sépare les commandes par des virgules.

| code | valeurs [int] | description |
| --- | --- | --- |
| BAT | 0 -> 100 | niveau de charge de la batterie en pourcentage |
| LIV | 0 -> 3 | nombre de vie restantes |
| FLP | 0 -> 1 | 1 si le robot est retourné |
| | | |
| LFT | 0 -> 100 | vitesse moteur gauche [50 = stop] |
| RGT | 0 -> 100 | vitesse moteur droit [50 = stop] |
| ARM | 0 -> 1 | l'activation ou non des bras |

# calcul de mouvements
## déplacements
le déplacement du robot ce fait pas la biais de deux moteurs (un par coté) il faut donc varier la vitesse des deux moteurs pour obtenir l'angle de déplacement souhaité.

si on part du principe que le joystick nous donne deux valeur: `a: l'angle de direction` et `v: la vitesse du déplacement`. on considère également que l'angle 0° correspond a l'avant et 90° la gauche.

nous utiliseront deux équations:
- `eq1: cos(aπ/90)*v`
- `eq2: cos((90+a)π/90)*v`

mais ces fonctions ne peuvent pas être utilisée tout le temps, le tableau suivant décrit quelle valeur est a utiliser dans quel cas
| / | Left | Right |
| --- | --- | --- |
| 0°-90° | eq1 | 100 |
| 90°-180° | -100 | eq2 |
| 180°-270° | eq2 | -100 |
| 270°-360° | 100 | eq1 |

## bras

# niveau de charge
l'Arduino est relié à un pont diviseur de tension `R1=100Ω R2=220Ω` sur le port `A7`


# protection de charge
