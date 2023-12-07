Lien Backlog :  
[bras](https://www.youtube.com/watch?v=qIh3NEUt3yc)  
[supports](https://github.com/users/mux99/projects/1?pane=issue&itemId=44118006)  

Lien vidéo : 
[Présentation US](https://youtu.be/vuHbR7MtqsM)

# Tâche technique

La tâche technique consiste en la modélisation et l'analyse physique du système de bras et de fixation des servos dans le logiciel fusion 360.

## Description

"Les bras du robot doivent être fixés aux servos qui doivent eux-mêmes êtres fixés au robot, le tout de manière solide et sur"

Le meilleur moyen de réaliser le système bras-support autour des servos est de modéliser les pièces et de les imprimer en 3D.
L'impression 3D permet d'être plus flexible sur le design des pièces, permettant de s'adapter aux restrictions liées à la forme du robot. Cette solution est aussi plus économique, plus approchable par des étudiant et plus rapide que d'autre système de fabrication de pièces customisées.

Quelque soit le système de fabrication des pièces, un modèle 3D est primordiale, mais l'impression apporte aussi ses propres challenges liés à la géométrie des pièces où à la résistance structurelle.

## Critères d'acceptation

### Les bras
#### Design
- doivent avoir une taille leur permettant de soulever un poinds d'1kg chacun  
- doivent être capable de passer en dessous d'un robot adverse  
- doivent être capable de monter suffisament haut pour déloger les vie du robot adverse  
- doivent pouvoir se fixer au bras moteur des servos  
- doivent avoir une forme leur permettant d'avoir suffisament d'ampleur sans pour autant dépasser des fentes prévues au déplacement des bras
- les mains doivent être parallèles et au niveau du sol lorsque les servos sont à leur valeur minimum

#### Optimisation
- doivent être imprimable en 3D
- doivent pouvoir être assemblé de manière simple et sûre
- doivent être suffisament résistant pour supporter le travail attendu
- doivent économiser le plus de filament d'impression 3D possible sans compromettre son intégrité structurelle

### Les supports
#### Design
- doivent permettre de maintenir les servos en place
- ne doivent pas empiéter sur la trajectoir des bras
- doivent se fixer à la paroie du robot
- doivent servir de support à la paroi du robot
- doivent positioner les servos de manière à permettre les mouvement requis des bras
- doivent positioner les servos de manière à prendre le moins de place possible

#### Optimisation
- doivent être imprimable en 3D
- doivent être suffisament résistant pour supporter le mouvement des servos
- doivent économiser le plus de filament d'impression 3D possible sans compromettre son intégrité structurelle

## Analyse

Le design du système bras-support à commencé par les bras, et la première étape du design des bras aura été de définir les caractéristique principales avant de commencer la modélisation. 

L'estimation de départ du poids du robot tournait autour des 2kg. Par conséquent la décision a été prise que chaque bras devrait être capable de soulever au minimum 1kg. La force des servos étant de 19 Kg.cm, pour soulever une masse de 1kg, la taille de bras maximum est de 19cm.

![image](https://github.com/mux99/pocket-bot/assets/143200635/404a22d8-c52a-426f-83e6-eba5126dfeb5)

Ensuit un processus de design itératif à permis d'arriver à une forme de bras permettant de répondre à tous les besoins de forme (taille, forme, angle, insert du bras moteur, hauteur au sol)

![rect1171](https://github.com/mux99/pocket-bot/assets/143200635/ccc38e32-ebd2-4ea1-a820-30a4ba4f44a9)

La "dernière" étape du design de la forme des bras est lié à l'assemblage et à l'impression 3D, des jeux doivent être introduits pour que tout s'emboite correctement, ainsi que des inserts pour les têtes des tiges M3 et des boulons. Si des pièces doivent être imprimés dans des orientations différentes, il faut aussi designer la manière dont ces pièces vont être assemblées après l'impression.

![image](https://github.com/mux99/pocket-bot/assets/143200635/eb913833-ef14-4041-be9d-ff411a535e24)

Une fois qu'un design respecte les différents critères de forme le processus d'optimisation peut commencer, celui-ci utilise les fonctionnalitées de simulation de fusion 360 et se passent en 4 étapes : 
- Simulation de stresse static (permettant de confirmer que la pièce peut supporter la charge attendue)
![lolnew](https://github.com/mux99/pocket-bot/assets/143200635/8f1655d3-4f62-4d6c-9b15-06e81961f545)
- Optimisation de forme (permettant de savoir quels partie de la pièce ne participent pas à la rendre plus solide)
![image](https://github.com/mux99/pocket-bot/assets/143200635/53266b42-d81f-409a-9a6b-2cdfe2f5702e)
- Correction de la forme (retirer les partie inutiles de la pièce)
![image](https://github.com/mux99/pocket-bot/assets/143200635/66681ecd-c459-4d3e-9a1e-c4d4e956cfed)
- Deuxième simulation de stresse static (permet de vérifier que la pièce modifiée résiste toujours à la charge attendue)
![rect1275](https://github.com/mux99/pocket-bot/assets/143200635/560590c5-4738-4602-95b5-9f06b71602ca)

La phase d'optimisation a été réalisée à plusieurs reprises aussi bien sur les bras que pour les supports.

Une fois le design des bras définit, optimisé et analysé, le design des support à pu commencer. (Il est important de noter que le design des bras a continué d'évoluer en même temps que le design des supports du au processus itératif)

Le système de support a demandé beaucoup plus de réflexion que celui des bras car il est soumis à beaucoup plus de restrictions physiques. Il ne doit pas être un obstacle au parcours des bras, il doit aussi servir de pièce de jointure entre les différentes plaques d'acrylique, permettre de maintenir les bras à la bonne hauteur et permettre au servos d'être solidement fixés.
![rect1301](https://github.com/mux99/pocket-bot/assets/143200635/8e04c614-6a08-40df-9e84-d381474dfef2)

Le processus de design itératif a été encore une fois extrêmement pratique pour arriver à une solution solide, ingénieuse et simple en même temps. Les pièces étant plus petite que les bras, il était important qu'elle ne nécésite pas d'assemblage, par conséquent leur modélisation a été beaucoup plus complexe que celle des bras.
![rect1327](https://github.com/mux99/pocket-bot/assets/143200635/e9339511-34bf-42fa-b952-61fa99fa7622)

La phase d'optimisation n'a pas été aussi utile que pour les bras, mais a malgré tout permise de confirmer la solidité des pièces.

![rect1444](https://github.com/mux99/pocket-bot/assets/143200635/fde4f396-101f-41b2-b87e-913507adc88c)
![rect1470](https://github.com/mux99/pocket-bot/assets/143200635/c87d5f74-c1e4-4182-a213-766a7c519875)

