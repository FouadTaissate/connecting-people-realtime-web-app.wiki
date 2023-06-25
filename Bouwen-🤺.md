# Home page
## Wensen opdrachtgever
Op 11 Mei tijdens de vorige sprint hadden we een sprint review met de opdrachtgever. In deze sprint review heb ik mijn home page laten zien aan de opdrachtgever. Ze gaf me toen wat feedback daarop.

<img src= "https://github.com/Trisjan/performance-matters-optimized-website/assets/61830362/29f714bc-6018-4910-8fb5-c5b24da9b5b6" width= 400px>

In deze feedback gaf ze aan dat er een nieuw design is voor de home page en ze vroeg me of ik dit ontwerp toe kon passen.

## Huidig design
Dit is het huidige design van de home page. Ik heb dit gemaakt met het [Figma prototype](https://www.figma.com/proto/BcmZb4clafkTX1UM1GN3F2/Prototype-v3-Visual-Thinking-in-het-HBO?node-id=21-995&starting-point-node-id=21%3A995&scaling=scale-down) van de opdrachtgever als voorbeeld.

<img src= "https://github.com/FouadTaissate/connecting-people-realtime-web-app/assets/61830362/59d59f08-bf87-4624-9aa1-2a71ff0f786c" width= 500px>

## Ontwerp opdrachtgever
Hieronder is het nieuwe ontwerp van de opdrachtgever te zien.

https://xd.adobe.com/view/a241fc42-e501-4a37-b561-4a42e80040aa-f712/

<img src= "https://github.com/FouadTaissate/connecting-people-realtime-web-app/assets/61830362/4f834ef3-e5ca-4e9c-b2d5-9fb1f22c8196" width= 500px> <br>
<img src= "https://github.com/FouadTaissate/connecting-people-realtime-web-app/assets/61830362/1df90a6c-e753-4e6b-bd52-3042d572c470" width= 500px> <br>
<img src= "https://github.com/FouadTaissate/connecting-people-realtime-web-app/assets/61830362/f2c41d14-d3ee-42e1-accf-d5031a79af12" width= 500px> <br>
<img src= "https://github.com/FouadTaissate/connecting-people-realtime-web-app/assets/61830362/30a09115-c70d-4866-86e2-a261162a9351" width= 500px>

## Wat moet er veranderen
Zoals je kunt zien is het nieuwe ontwerp veel uitgebreider. Er zijn veel meer hexagons die allemaal op verschillende posities op de pagina te zien zijn. Ook hebben ze andere kleuren en andere formaties. Ik ga dit doen door 4 verschillende grids te maken. 1 voor elke sectie van de home page.

### Moeilijkheden
* Het positioneren van de hexagons zou moeilijk kunnen zijn aangezien ze allemaal anders zijn.
* Ook het combineren van kleuren in de hexagons kan voor problemen zorgen. In de huidige versie van de home page geef ik de hexagons kleur door een `background-color` op de span van de hexagon te zetten. Ik ga ervoor moeten zorgen dat ik meerdere kleuren mee kan geven.

## Custom properties
Tijdens het bouwen van dit product hebben we gebruik gemaakt van kleuren in custom properties zetten zodat we zeker ervan waren dat de kleuren het zelfde zouden uitkomen als je de juiste property gebruikt.
``` css
:root {
  font-size: 20px;

  /* Visual Thinking: Primary Colors:
    Zie kleuren styleguide of eventueel Figma designs voor gebruik! 
    */
  --vtDarkBlue: #090940;
  --vtLightBlue: #67c5d1;
  --vtYellow: #feb51e;
  --vtRed: #f96c4f;
  --vtWhite: #ffffff;

  /* Visual Thinking: Primary Colors Lichtere versies, ongeveer 80%, 50%, 30% en 10% opacity van de originele kleuren ^
    Zie kleuren styleguide of eventueel Figma designs voor gebruik! 
    */
  --vtDarkBlue-80: #3a3a66;
  --vtDarkBlue-50: #6b6b8c;
  --vtDarkBlue-30: #9d9db3;
  --vtDarkBlue-10: #ceced9;

  --vtLightBlue-80: #85d1da;
  --vtLightBlue-50: #a4dce3;
  --vtLightBlue-30: #c2e8ed;
  --vtLightBlue-10: #e1f3f6;

  --vtYellow-80: #fec44b;
  --vtYellow-50: #fed378;
  --vtYellow-30: #ffe1a5;
  --vtYellow-10: #fff0d2;

  --vtRed-80: #fa8972;
  --vtRed-50: #fba795;
  --vtRed-30: #fdc4b9;
  --vtRed-10: #fee2dc;

  /* Visual Thinking: Grijstinten:
    Zie kleuren styleguide of eventueel Figma designs voor gebruik!
     Word vaak gebruikt voor backgrounds en borders. 
    */

  --vtGrey-80: #c0beb9;
  --vtGrey-50: #e0dedc;
  --vtGrey-10: #f9f8f8;

  /* Visual Thinking: Secondary colors,
    Zie kleuren styleguide of eventueel Figma designs voor gebruik! 
    Word gebruikt als steunkleuren bv: kleurcoderen van categorieën
    */

  --vtSec-Red: #af1301;
  --vtSec-Red-30: #fbc5b4;
  --vtSec-Green: #169861;
  --vtSec-Green-30: #63c09f;
  --vtSec-LightBlue: #4fbbc2;
  --vtSec-DarkBlue: #31439c;
  /* <--- deze kleur is de blauwe balk van de tekenmethodes detailpagina */
  --vtSec-Brown: #8b3a00;
  --vtSec-Orange: #fe6f07;

  /* Visual Thinking: Fonts,
    */

  --vtPrimaryFont: "rigid-square", sans-serif;
  --vtSecondaryFont: "yrsa", serif;

  overflow-x: hidden;
  font-family: var(--vtSecondaryFont);
}
```

## Grids
Ik heb 4 verschillende grid-containers gemaakt. 1 voor elke sectie van de pagina. In deze grid-containers geef ik elke hexagon een aparte `grid-column-start`, `grid-column-end` en `grid-row-start`. Hiermee kan ik de positities van de hexagons binnen de container manipuleren.
  
```
.grid-container {
  display: grid;
  grid-template-columns: auto;
  margin-top: 1%;
  justify-content: center;
}

.blue,
.h3-blue {
  grid-column-start: 2;
  grid-column-end: 4;
  grid-row-start: 3;
}

.yellow,
.h3-yellow {
  grid-column-start: 6;
  grid-column-end: 8;
  grid-row-start: 3;
}

.light-blue,
.h3-light-blue {
  grid-column-start: 3;
  grid-column-end: 5;
  grid-row-start: 4;
}

.red,
.h3-red {
  grid-column-start: 5;
  grid-column-end: 7;
  grid-row-start: 4;
}

.gray1,
.h3-gray1 {
  grid-column-start: 1;
  grid-column-end: 3;
  grid-row-start: 4;
}

.gray2,
.h3-gray2 {
  grid-column-start: 7;
  grid-column-end: 9;
  grid-row-start: 4;
}
```

### Waarom Grids
Ik heb gebruik gemaakt van grids omdat je met behulp van grids controle hebt over de positioneren van elementen, zonder dat je het `position` attribuut aan hoeft te passen (je hoeft geen `position: absolute` te gebuiken of iets dergelijks). Hierdoor ziet de pagina er hetzelfde uit op schermen van verschillende formaten.

# Realtime using sockets
## Tipruimte

Onze tipruimte is een realtime chatroom gebaseerd op de 'my first chatroom' deeltaak. We hebben de sockets op dezelfde manier gebruikt als we allemaal in onze chatroom ook hadden gedaan. 

``` js
import express from "express";
import { Server } from "socket.io";
import { createServer } from "http";

const server = express();
const http = createServer(server);
const ioServer = new Server(http);
const port = process.env.PORT || 4000;
const historySize = 50;

let history = [];

  client.emit("history", history);

  client.on("message", (message) => {
    while (history.length > historySize) {
      history.shift();
    }
    history.push(message);

    console.log(`user ${client.id} sent message: ${message}`);

    ioServer.emit("message", message);
  });

```

Met deze code zorgden we ervoor dat er een dubbele punt achter de auteur werd geplaatst en dat beide input-velden na het sturen van een tip geleegd worden. 

``` js
document.querySelector("form").addEventListener("submit", (event) => {
  event.preventDefault();
  if (inputName.value && inputTip.value) {
    socket.emit("message", inputName.value + ": " + inputTip.value);
    inputName.value = "";
    inputTip.value = "";
  }
});

```
De tipruimte zelf bestaat uit een ul en een form. In de ul worden alle ingezonden tips afgebeeld. De form wordt gebruikt om een tip in te vullen en te verzenden.

De ingezonden tips worden als een grid ingeladen:

``` css
.tiproom section {
  background-color: var(--vtSec-DarkBlue);
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: 1fr;
  grid-column-gap: 0px;
  grid-row-gap: 2rem;
  padding-left: 1rem;
}
```

### Bronnen
* [Justus git](https://github.com/ju5tu5/barebonechat)
* [Socket.io documentatie](https://socket.io/docs/v4/)


## Tekenruimte

Voor de tekenruimte heb ik sockets gebruikt zodat meerdere mensen samen op één canvas kunnen tekenen.

Ik heb een canvas gemaakt met p5.js, zodat je erop kunt tekenen. Door de p5.js-bibliotheek als een script-tag in mijn head te linken, kon ik p5 gebruiken in mijn JavaScript-bestand.
p5 is een JavaScript bibiliotheek waarmee je interactieve grafische toepassingen kan maken.

````
let ioServer = io();

// Geef deze client een random kleur
const randomBetween = (min, max) =>
  min + Math.floor(Math.random() * (max - min + 5));
let colorR = randomBetween(0, 255);
let colorG = randomBetween(0, 255);
let colorB = randomBetween(0, 255);

// canvas setup
function setup() {
  createCanvas(1850, 750);
  background(235, 235, 235);
}

ioServer.on("mouse", (mouseData) => {
  noStroke();
  fill(mouseData.colors[0], mouseData.colors[1], mouseData.colors[2]);
  ellipse(mouseData.x, mouseData.y, 25, 25);
});

function newDrawing(dataNew) {
  noStroke();
  fill(colorR, colorG, colorB);
  ellipse(mouseX, mouseY, 25, 25);

  var dataNew = {
    x: mouseX,
    y: mouseY,
    colors: [colorR, colorG, colorB],
  };

  ioServer.emit("newMouse", dataNew);
}

function mouseDragged() {
  noStroke();
  fill(colorR, colorG, colorB);
  ellipse(mouseX, mouseY, 25, 25);

  var mouseData = {
    x: mouseX,
    y: mouseY,
    colors: [colorR, colorG, colorB],
  };

  ioServer.emit("mouse", mouseData);
}

// drawing function
function draw() {}

````

````
  client.on("mouse", (mouseData) => {
    // stuur  de muis data
    client.broadcast.emit("mouse", mouseData);
  });

  client.on("newMouse", (dataNew) => {
    // stuur de muis new data
    ioServer.emit("newMouse", dataNew);
  });
````

## Viewcounter
