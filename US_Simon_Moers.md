## Tâche technique
La Tâche technique concerne le développement de la mise en page de la télécommande pour contrôler un robot à l'aide de Svelte. Voici les détails de la User Story :

En tant que développeur, je dois créer la mise en page de la télécommande pour le contrôle du robot en utilisant Svelte. La page de contrôle doit inclure:

### les éléments suivants :

- Pourcentage de Batterie : Affichage du pourcentage de la batterie avec une icône de couleur en fonction du pourcentage.

-  Nombre de Vies : Affichage du nombre de vies restantes du robot en haut à gauche de la page.

- Joystick : Implémentation d'un joystick pour le déplacement du robot. Le joystick doit être visible et comporter une partie intérieure qui peut être déplacée jusqu'à l'extérieur du cercle extérieur. Si l'utilisateur clique et sort du cercle extérieur, tant qu'il n'a pas lâché le clic, le bouton intérieur du joystick reste sur le cercle extérieur.

- Bouton d'Actionnement des Bras : Création d'un bouton d'actionnement des bras du robot. Le bouton doit être d'une taille similaire au bouton extérieur du joystick.

### Critères d'Acceptation 

- Tous les éléments de la page sont présents.
- Le pourcentage de la batterie est affiché avec une icône de couleur appropriée, et le pourcentage est affiché à l'intérieur.
- Le nombre de vies restantes du robot est affiché en haut à gauche.
- Le joystick est visible et comporte une partie intérieure qui peut être déplacée jusqu'à l'extérieur du cercle extérieur.
- Le bouton d'actionnement des bras est visible et change de couleur au survol.
- La page est responsive pour les téléphones.

### Procédure :
1. Utiliser Svelte pour créer les composants nécessaires.
2. Mettre en place le rendu du pourcentage de la batterie avec une icône de couleur.
3. Afficher le nombre de vies restantes du robot.
4. Implémenter le joystick pour le déplacement.
5. Créer le bouton d'actionnement des bras.
6. Tester l'apparence de la télécommande pour s'assurer que tous les éléments sont correctement positionnés et stylisés.

## Fonctionnement Technique :

Le fonctionnement technique de la télécommande implique plusieurs composants Svelte et scripts JavaScript. Les principaux points sont les suivants :

1. Initialisation : Le script page.svelte s'occupe de l'initialisation des éléments de la page, tels que le joystick, le bouton d'action, la batterie, et les vies.

2. Mise à Jour : La mise à jour de la batterie et des vies est gérée par le script update.js. Il met à jour visuellement le pourcentage de la batterie et affiche les vies restantes.

3. Contrôle au Clavier : Le script key.js gère le contrôle du joystick à l'aide du clavier. Il détecte les touches enfoncées et relâchées pour déplacer le joystick.

4. Contrôle au Joystick : Le script joystick.js gère le déplacement du joystick à la souris. Il détecte les mouvements de la souris pour ajuster la position du joystick.

5. Configuration : Le fichier config.js contient les configurations telles que le pourcentage initial de la batterie, le nombre initial de vies, etc.

### Fichier +page.svelte:
Ce fichier est responsable de l'initialisation des éléments de la page, tels que le joystick, le bouton d'action, la batterie, et les vies. Il utilise Svelte pour définir les éléments HTML et gère les événements tels que le déplacement du joystick à la souris, le contrôle au clavier, et la mise à jour visuelle de la batterie et des vies.

**Les différentes fonctions**

La fonction **init** est responsable de l'initialisation des éléments de la page, tels que le joystick, le bouton d'action, la batterie, et les vies. Elle attache également les gestionnaires d'événements nécessaires, comme le démarrage du glisser-déposer pour le joystick et la détection des touches du clavier.
Fonction onMount:

La fonction **onMount** est un crochet de cycle de vie de Svelte qui est appelé après que le composant a été ajouté au DOM. Dans ce contexte, elle est utilisée pour récupérer les références des éléments de la page, comme le joystick, le bouton d'action, etc., et appeler la fonction init.
Fonction afterUpdate:

La **fonction afterUpdate** est un autre crochet de cycle de vie de Svelte qui est appelé après que le composant et ses enfants ont été mis à jour. Elle est utilisée pour appeler les fonctions de mise à jour de la batterie et des vies après chaque mise à jour.

```
<script>
  import { onMount, afterUpdate } from 'svelte';
  import { startDrag, endDrag, moveJoystick } from './scripts/joystick.js';
  import { updateBattery, updateLives } from './scripts/update.js';
  import { handleKeyDown, handleKeyUp } from './scripts/key.js'

  let joystick, outerCircle, actionButton, batteryPercentage, lifeContainer, batteryIcon;
  

  onMount(() => {
    joystick = document.getElementById('joystick');
    outerCircle = document.getElementById('outerCircle');
    actionButton = document.getElementById('actionButton');
    batteryPercentage = document.getElementById('batteryPercentage');
    lifeContainer = document.getElementById('lifeContainer');
    batteryIcon = document.getElementById('batteryIcon');
    init();
  });

  afterUpdate(() => {
    updateBattery();
    updateLives();
  });

  function init() {
    joystick.addEventListener('mousedown', startDrag);
    document.addEventListener('mouseup', endDrag);
    document.addEventListener('mousemove', moveJoystick);

    // Attach other event listeners as needed
    // actionButton.addEventListener('click', activateArms);

    document.addEventListener('keydown', handleKeyDown);
    document.addEventListener('keyup', handleKeyUp);
  }
  
</script>
<style>
    :root{
        --bt-image: url("https://cdn-icons-png.flaticon.com/512/9173/9173887.png");
    }

    body {
        font-family: 'Avenir', sans-serif;
        overflow: hidden;
        height: 100vh;
        background-color: #13151f;
        -moz-user-select: none;
    }

    :global(.life-icon) {
      width: 5vh;
      height: 5vh;
      margin-right: 2vh;
      margin-left: 2vh;
    }

    #lifeContainer {
        justify-content: center;
        align-items: center;
        display: flex;
        margin-top: 5vh;
    } 

    .battery {
        position: absolute;
        top: 3vh;
        right: 3vh;
    }

    .battery-icon {
        border-radius: 1vh;
        width: 10vh;
        height: 4vh;
        border: 1px solid white;
        position: absolute;
        top: 2vh;
        right: 5vh;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    #batteryPercentage {
        color: #fff;
    }

    .action-button {
        position: absolute;
        bottom: 20%;
        right: 15%;
        text-align: center;
        justify-content: center;
        border: 3px solid transparent;
        border: 1px solid #ffffff;
        border-radius: 50%;
        cursor: pointer;
    }

    .button-text {
        width: 15vh ;
        height: 15vh;
        border-radius: 50%;
        background-color: rgba(255, 255, 255, 0.2);
        color: #fff;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 2vh;
    }

    .action-button:hover {
        background-color: rgba(255, 255, 255, 0.07);
    }

    .joystick-container {
        position: absolute;
        top: 33%;
        left: 15%;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .outer-circle {
        position: relative;
        width: 35vh;
        height: 35vh;
        border: 1px solid #ffffff;
        border-radius: 50%;
    }

    .circle-around {
        position: absolute;
        width: 103%;
        height: 103%;
        border: 2px solid #ffffff;
        border-radius: 50%;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
    }

    .joystick {
        width: 16vh;
        height: 16vh;
        cursor: pointer;
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        border-radius: 50%; 
        background-color: rgba(255, 255, 255, 0.2);
        box-shadow: 0 0 10px rgba(255, 255, 255, 0.6);
        border: 4px solid #ffffff;
    }

    #btcontainer {
        position: absolute;
        top: 5vh;
        left: 7vh;
    }

    #bluetooth_button {
        margin: auto auto;
        border-radius: 50%;
        height: 8vh;
        width: 8vh;
        border-color: #A8A9AD;
        border-width: 3px;
        background-image: var(--bt-image);
        background-size: contain;
        background-repeat: no-repeat;
    }
    #bluetooth_button.connected { border-color: #00ff00;}
    #bluetooth_button.disconnected {border-color: #f00102;}
    #bluetooth_button.connecting {border-color: #fd9621;}

    @media screen and (max-width: 767px) and (orientation: portrait) {
        #bluetooth_button { height: 6vh; width: 6vh; }
        .lives { margin-top: 15vh; }
        #btcontainer { position: absolute; top: 4vh; }
        :global(.life-icon) { width: 4vh; height: 4vh; }
        .battery-icon { width: 8vh; height: 3vh; }
        .outer-circle { width: 25vh; height: 25vh; }
        .joystick { width: 10vh; height: 10vh; }
        .button-text { width: 10vh ; height: 10vh; }
        .joystick-container { top: 60%; left: 15%; }
        .action-button { bottom: 50vh; }
    }

    @media screen and (max-width: 950px) and (orientation: landscape) {
        #bluetooth_button { height: 18vh; width: 18vh; }
        :global(.life-icon) { width: 10vh; height: 10vh; }
        .battery-icon { width: 25vh; height: 10vh; }
        .outer-circle { width: 55vh; height: 55vh; }
        .joystick { width: 25vh; height: 25vh; }
        .button-text { width: 35vh ; height: 35vh; }
        .joystick-container { top: 25%; }
    }
</style>

<body onload="init();">
    <div class="battery">
        <div class="battery-icon" id="batteryIcon">
            <span id="batteryPercentage"></span>
        </div>
    </div>    
    <div class="lives">
        <div id="lifeContainer" class="life-container"></div>
    </div>
    <div class="action-button" id="actionButton">
        <div class="button-text">
            <p>Press to move arms</p>
        </div>
    </div>
    <div class="joystick-container">
        <div id="outerCircle" class="outer-circle">
            <div class="circle-around"></div>
        </div>
        <div id="joystick" class="joystick">
            <div class="inner-circle"></div>
        </div>
    </div>
    <div id="btcontainer"><button id="bluetooth_button" type="button" class="disconnected"
        onclick="bluetooth_click()"></button>
    </div>
</body>
```

 ### Fichier update.js:

Ce fichier gère la mise à jour visuelle du pourcentage de la batterie et des vies.

**Les différentes fonctions**

La fonction **updateLives** met à jour visuellement le nombre de vies restantes sur la page. Elle crée des icônes de cœur (images) en fonction du nombre actuel de vies et les affiche.
Fonction updateBattery:

La fonction **updateBattery** met à jour visuellement le pourcentage de la batterie sur la page. Elle ajuste la couleur de fond de l'icône de batterie en fonction du pourcentage actuel, créant ainsi un effet de dégradé.
Fonction getGradientColor:

La fonction **getGradientColor** est une fonction auxiliaire utilisée par updateBattery pour déterminer la couleur de fond en fonction du pourcentage de batterie. Elle retourne une couleur spécifique en fonction de tranches de pourcentage.

```
import { lives_conf, batteryPercent_conf } from './config.js'
let lives = lives_conf;
let batteryPercent = batteryPercent_conf;

export function updateLives() {
    lifeContainer.innerHTML = '';

    for (let i = 0; i < lives; i++) {
      const lifeIcon = document.createElement('img');
      lifeIcon.classList.add('life-icon');
      lifeIcon.src = '/heart.svg';
      lifeContainer.appendChild(lifeIcon);
    }
}

export function updateBattery() {
    const percentage = batteryPercent || 100;
    batteryPercentage.textContent = `${percentage}%`;

    const gradientColor = getGradientColor(percentage);
    batteryIcon.style.background = `linear-gradient(to right, ${gradientColor} ${percentage}%, rgba(255, 255, 255, 0.3) 0%)`;
}

function getGradientColor(percentage) {
    if (percentage > 80) {
        return '#078a00';
    } else if (percentage > 60) {
        return '#748a01';
    } else if (percentage > 40) {
        return '#e08a03';
    } else if (percentage > 20) {
        return '#ce4501';
    } else if (percentage >= 0) {
        return '#bb0002';
    }
}
```

### Fichier key.js:

Ce fichier gère les événements du clavier pour le contrôle du joystick. Il détecte les touches enfoncées et relâchées pour ajuster la position du joystick. Les fonctions handleKeyDown et handleKeyUp sont appelées en réponse à ces événements, mettant à jour la position du joystick en conséquence.

**Les différentes fonctions**

La fonction **handleKeyChanges** est appelée lorsqu'une touche du clavier est enfoncée ou relâchée. Elle calcule la nouvelle position du joystick en fonction des touches enfoncées et met à jour la position du joystick en conséquence.
Fonction handleKeyDown:

La fonction **handleKeyDown** est un gestionnaire d'événements appelé lorsqu'une touche du clavier est enfoncée. Elle met à jour l'état des touches enfoncées et appelle handleKeyChanges.
Fonction handleKeyUp:

La fonction **handleKeyUp** est un gestionnaire d'événements appelé lorsqu'une touche du clavier est relâchée. Elle met à jour l'état des touches enfoncées et appelle handleKeyChanges.

```
import { resetJoystickPosition, updatePosition  } from './joystick.js';
import { joystickPosition_conf, smoothingFactor, keysPressed_conf } from './config.js';

let joystickPosition = joystickPosition_conf;
let keysPressed = keysPressed_conf;

function handleKeyChanges() {
    const targetX = (keysPressed.d ? 1 : 0) - (keysPressed.q ? 1 : 0);
    const targetY = (keysPressed.s ? 1 : 0) - (keysPressed.z ? 1 : 0);

    joystickPosition.x += smoothingFactor * (targetX - joystickPosition.x);
    joystickPosition.y += smoothingFactor * (targetY - joystickPosition.y);

    const angle = Math.atan2(joystickPosition.y, joystickPosition.x);
    const distance = Math.min(outerCircle.clientWidth / 2, outerCircle.clientHeight / 2);

    updatePosition(angle, distance);

    const limitedX = Math.cos(angle) * distance;
    const limitedY = Math.sin(angle) * distance;
    joystick.style.transform = `translate(-50%, -50%) translate(${limitedX}px, ${limitedY}px)`;

    if (!(keysPressed.z || keysPressed.q || keysPressed.d || keysPressed.s)) {
      resetJoystickPosition();
    }
}

export function handleKeyDown(event) {
    const key = event.key.toLowerCase();

    if (keysPressed.hasOwnProperty(key)) {
        keysPressed[key] = true;
        handleKeyChanges();
    }
}

export function handleKeyUp(event) {
    const key = event.key.toLowerCase();

    if (keysPressed.hasOwnProperty(key)) {
        keysPressed[key] = false;
        handleKeyChanges();
    }
}
```

### Fichier joystick.js:

Ce fichier gère le déplacement du joystick à la souris. Il utilise les configurations initiales pour suivre le déplacement de la souris et ajuster la position du joystick en conséquence. Les fonctions moveJoystick, startDrag, endDrag, updatePosition, et resetJoystickPosition contrôlent le comportement du joystick.

**Les différentes fonctions**

La fonction **moveJoystick** est appelée lors du déplacement du joystick à la souris. Elle calcule la nouvelle position du joystick en fonction du mouvement de la souris par rapport au cercle extérieur et met à jour l'affichage en conséquence.
Fonction startDrag:

La fonction **startDrag** est appelée lorsqu'un clic de souris commence sur le joystick. Elle active le mode de "drag" (glisser) pour permettre au joystick de suivre le mouvement de la souris.
Fonction endDrag:

La fonction **endDrag** est appelée lorsque l'utilisateur relâche le clic de souris après avoir déplacé le joystick. Elle désactive le mode de "drag" et réinitialise la position du joystick à sa position initiale.
Fonction updatePosition:

La fonction **updatePosition** met à jour la position du joystick en fonction de l'angle et de la distance spécifiés. Elle est utilisée pour ajuster la position du joystick lors du déplacement à la souris.
Fonction resetJoystickPosition:

La fonction **resetJoystickPosition** remet le joystick à sa position initiale au centre du cercle extérieur. Elle est appelée lorsque l'utilisateur relâche le joystick.
Fonction calculateMotorSpeeds:

La fonction **calculateMotorSpeeds** prend l'angle et la distance actuels du joystick et calcule les vitesses des moteurs correspondantes. Cela pourrait être utilisé dans un contexte de contrôle moteur pour déplacer un objet en fonction du mouvement du joystick.

```
import { isDragging_conf, distanceJoystick_conf, angleJoystick_conf } from './config.js'

let isDragging = isDragging_conf;
let distanceJoystick = distanceJoystick_conf;
let angleJoystick = angleJoystick_conf;

export function moveJoystick(e) {
    if (isDragging) {
        const rect = outerCircle.getBoundingClientRect();
        const offsetX = e.clientX - rect.left - rect.width / 2;
        const offsetY = e.clientY - rect.top - rect.height / 2;
        const maxDistance = rect.width / 2;
        let distance = (Math.hypot(offsetX, offsetY) / maxDistance) * 100;
        distance = Math.min(distance, 100);
        let logicAngle = (Math.atan2(offsetY, offsetX) * 180) / Math.PI;
        let displayAngle = (logicAngle + 360 + 90) % 360;
        displayAngle = 360 - displayAngle;
        updatePosition(displayAngle, distance);
        const limitedX = Math.cos((logicAngle * Math.PI) / 180) * (distance / 100) * maxDistance;
        const limitedY = Math.sin((logicAngle * Math.PI) / 180) * (distance / 100) * maxDistance;
        joystick.style.transform = `translate(-50%, -50%) translate(${limitedX}px, ${limitedY}px)`;
        console.log(displayAngle);
        console.log(distance);
    }
}

export function startDrag(e) {
    isDragging = true;
    moveJoystick(e);
}

export function endDrag(e) {
    if (isDragging) {
        isDragging = false;
        resetJoystickPosition();
    }
}

export function updatePosition(angle, distance) {
    angleJoystick = angle;
    distanceJoystick = distance;
    console.log(calculateMotorSpeeds(angleJoystick, distanceJoystick));
}

export function resetJoystickPosition() {
    joystick.style.transform = 'translate(-50%, -50%) translate(0, 0)';
    updatePosition(0, 0);
}

export function calculateMotorSpeeds(angle, distance) {
    const eq1 = Math.cos((angle * Math.PI) / 90) * distance;
    const eq2 = Math.cos(((90 + angle) * Math.PI) / 90) * distance;
    let left, right;
    if (angle < 90) {
      left = eq1;
      right = distance;
    } else if (angle < 180) {
      left = -distance;
      right = eq2;
    } else if (angle < 270) {
      left = eq2;
      right = -distance;
    } else {
      left = distance;
      right = eq1;
    }
    return { left, right };
}
```

### Fichier config.js:

Ce fichier contient les configurations initiales telles que le pourcentage initial de la batterie, le nombre initial de vies, etc. Ces configurations sont utilisées dans d'autres fichiers pour initialiser et ajuster le comportement de la télécommande.

```
export let isDragging_conf = false;
export let distanceJoystick_conf = 0;
export let angleJoystick_conf = 0;
export let batteryPercent_conf = 25;
export let lives_conf = 3;
export let joystickPosition_conf = { x: 0, y: 0};
export let keysPressed_conf = { z: false, q: false, d: false, s: false};
export const smoothingFactor = 0.1;
```

### Schéma des Fichiers :

src  
|  
+-- routes  
|   |  
|   +-- controller  
|       |  
|       +-- scripts  
|       |   |  
|       |   +-- joystick.js  
|       |   +-- key.js  
|       |   +-- update.js  
|       |  
|       +-- config.js  
|       +-- page.svelte  
|  
+-- App.svelte  
+-- main.js  

Dans ce schéma, le dossier controller regroupe tous les fichiers spécifiques à la télécommande, y compris les scripts et la configuration. Le composant principal est page.svelte, et l'application est lancée depuis main.js.


## Tests

Dans le cadre de cette tâche technique il serait très compliqué de tester le code svelte pour la route controller spécifiquement.

## Liens

- [Mise en page de la télécommande et intégration avec svelte - TT](https://github.com/users/mux99/projects/1/views/1?pane=issue&itemId=44842587)
- [Vidéo de présentation](https://ephec.sharepoint.com/:v:/r/sites/Projetdintgrationtudiants2023-G7-PocketBot/Documents%20partages/G7-PocketBot/US%20Perso_Simon%20Moers.mp4?csf=1&web=1&e=jvIdx5&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

