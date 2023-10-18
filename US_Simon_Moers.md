## Analyse US perso
### description
Le but ici est de concevoir les roues du robot mécanique de manière à garantir que la chenille qui sera installée autour de ces roues s'insère de manière optimale. Cette conception vise en fait à assurer une performance maximale. A partir des dimensions de la chenille (HTD - 5M) je veux concevoir notamment la face extérieur de la roue par rapports a toutes les dimensions disponibles en cohérence avec le reste du robot.

### critères d'acceptation
- La modélisation 3D des roues doit être réalisée de manière précise, en respectant les dimensions spécifiques pour permettre une insertion parfaite de la chenille.
- je dois prendre en compte les tolérances dimensionnelles pour garantir un ajustement serré mais non contraignant de la chenille.
- La conception doit permettre un entretien facile et le remplacement rapide des roues en cas de besoin dans le futur
- Les modèles 3D doivent être conçus pour faciliter la production, y compris l'usinage ou l'impression 3D, en garantissant une fabrication sans erreur.

### spécificités
Tâche technique spécifique au projet, elle permet de prochainement faire avancer le robot de manière optimale. Utilisation du fusion 360 pour modélisation 3D et des schémas et calcules pour les dimensions. 
Tâche prioritaire: plus tôt le modèle 3D est réalisé plus tôt le test peut être appliqué.

### Implémentation
Il n'y a pas beaucoup d’étapes étant donné qu'il s'agit d'une implémentation 3D
1. prise en comptes des dimensions
notes:
```
HTD5M
Diamètre 70mm

dents: 45
diamètre primaire: 71.62
diamètre extérieure: 70.48
Le caoutchouc doit dépasser en hauteur (pour ne pas rouler sur le pla) et doit être à "l'intérieur" des roues
Largeur du caoutchouc = 30mm
Prévoir minimum 2mm pour le côté exterieur qui dépasse du caoutchouc
```
2. prise en compte de la chenille

extérieur chenille:

![image](https://github.com/mux99/PocketBot/assets/92318644/66b79fe6-9fae-4081-8b3e-6b588c3f36a1)

global:

![image](https://github.com/mux99/PocketBot/assets/92318644/97985f17-db88-49d0-a113-8cda08630330)


3. fusion 360

![image](https://github.com/mux99/PocketBot/assets/92318644/1e6f7dd1-e30b-4fdd-b286-7811c06a547e)


### liens
- US: [lien US](https://github.com/users/mux99/projects/1/views/1?pane=issue&itemId=40687614)
note: je parle dans la vidéo de 6 roues par chenille mais il y'aura en fait 3 roues par chenille
- vidéo: [lien vidéo explicative](https://ephec-my.sharepoint.com/:v:/g/personal/he202071_students_ephec_be/ESSbB4_oSlFOkfuzglrlDmcBuVCtVCTmljbDvaXcoarM5Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=MNhhoA)
