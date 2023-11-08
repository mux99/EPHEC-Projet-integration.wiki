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
nous allons travailler avec une série de commandes suivie de leurs valeur, sans espaces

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


## bras

# niveau de charge

# protection de charge
