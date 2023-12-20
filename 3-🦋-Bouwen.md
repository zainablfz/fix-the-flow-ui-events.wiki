Na ht schetsen begon ik een idee te krijgen hoe ik het coderen van de animaties zou aanpakken. Hieronder heb ik uitgelegd hoe ik de animaties heb gecodeerd in JS en de uitleg ervan. Ik heb hier meestal gebruik gemaakt van de 3 stappenplan van JS (selecteren -> EventListener -> function)

## Button 1 | Frontend

``` JavaScript

let frontend = document.querySelector('a:nth-of-type(1)')

frontend.addEventListener ('click', colorchange)
function colorchange(){
  console.log("button clicked");

frontend.classList.toggle('color');
}

```
### Uitleg van de code

`let frontend = document.querySelector('a:nth-of-type(1)')`: Dit zoekt naar het eerste <a>-element op de pagina. Het document.querySelector-gedeelte gebruikt de selector 'a:nth-of-type(1)' om het eerste anker <a>-element te vinden.

`frontend.addEventListener('click', colorchange)`: Nadat het element is geselecteerd, wordt er een event listener toegevoegd voor het 'click'-event. Telkens wanneer er op dit element wordt geklikt, wordt de functie colorchange uitgevoerd.

`function colorchange() { ... }`: Dit is de functie die wordt aangeroepen telkens wanneer er op het geselecteerde <a>-element wordt geklikt. Het doel van deze functie is om een klasse genaamd 'color' toe te voegen of te verwijderen van het geselecteerde element, afhankelijk van de huidige aanwezigheid van die klasse.

`console.log("button clicked");`: Dit commando logt de tekst "button clicked" naar de console telkens wanneer de link wordt aangeklikt. Dit is handig voor het controleren van acties in de console tijdens het testen van de functionaliteit.

`frontend.classList.toggle('color');`: Deze regel codeert de functionaliteit om de klasse 'color' toe te voegen of te verwijderen van het geselecteerde element (frontend). classList.toggle controleert of de klasse 'color' al aanwezig is op het element. Als dat zo is, verwijdert het deze klasse. Als de klasse niet aanwezig is, wordt deze toegevoegd.



## Button 2 | Design

``` JavaScript
let design = document.querySelector('a:nth-of-type(2)')

document.addEventListener('keydown', flip)

function flip(e) { 
  if(e.key == "f") { 
    console.log("we hebben een "+e.key) 
    design.classList.toggle('flip') 
  }
}

```
### Uitleg van de code

Deze code voert een actie uit op basis van het toetsenbordgebeurtenis ('keydown') dat op de hele pagina wordt gehoord:

`let design = document.querySelector('a:nth-of-type(2)')`: Dit zoekt naar het tweede <a>-element op de pagina. document.querySelector('a:nth-of-type(2)') selecteert het tweede anker <a>-element op de pagina.

`document.addEventListener('keydown', flip)`: Er wordt een event listener toegevoegd aan het document object om te luisteren naar het 'keydown'-event, dat wordt geactiveerd wanneer een toets op het toetsenbord wordt ingedrukt. De functie flip wordt aangeroepen telkens wanneer dit event optreedt.

`function flip(e) { ... }`: Dit is de functie die wordt uitgevoerd telkens wanneer er een toets wordt ingedrukt. De e parameter bevat informatie over het toetsenbord-event.

`if(e.key == "f") { ... }`: Deze voorwaarde controleert of de ingedrukte toets gelijk is aan de letter 'f'.

`console.log("we hebben een "+e.key)`: Als de ingedrukte toets 'f' is, wordt "we hebben een f" gelogd naar de console. Dit helpt bij het controleren en debuggen van de code.

`design.classList.toggle('flip')`: Als de ingedrukte toets 'f' is, wordt de klasse 'flip' toegevoegd of verwijderd van het geselecteerde <a>-element (design). classList.toggle controleert of de klasse 'flip' al aanwezig is op het element. Als dat zo is, verwijdert het de klasse. Als de klasse niet aanwezig is, wordt deze toegevoegd.


## Button 3 | &

``` JavaScript

let and = document.querySelector('a:nth-of-type(3)')

and.addEventListener('mouseover', turnaround)
function turnaround(){
  console.log("draaie")
  and.classList.toggle('turnaround')
}

```
### Uitleg van de code

`let and = document.querySelector('a:nth-of-type(3)')`: Hier wordt het derde <a>-element op de pagina geselecteerd. document.querySelector('a:nth-of-type(3)') zoekt naar het derde anker <a>-element op de pagina.

`and.addEventListener('mouseover', turnaround)`: Er wordt een event listener toegevoegd aan het geselecteerde <a>-element. Deze luisteraar is geactiveerd wanneer de muiscursor over het element beweegt ('mouseover'-event). Telkens wanneer dit event plaatsvindt, wordt de functie turnaround uitgevoerd.

`function turnaround() { ... }`: Dit is de functie die wordt uitgevoerd telkens wanneer de muiscursor over het derde <a>-element beweegt.

`console.log("draaie")`: Deze regel logt "draaie" naar de console telkens wanneer het 'mouseover'-event wordt geactiveerd. Dit helpt bij het controleren en debuggen van de code.

`and.classList.toggle('turnaround')`: Hier wordt de klasse 'turnaround' toegevoegd aan of verwijderd van het geselecteerde <a>-element (and). Als de klasse al aanwezig is, wordt deze verwijderd; als deze niet aanwezig is, wordt deze toegevoegd. Dit resulteert in een CSS-gebaseerde draai-animatie of visuele wijziging van het element, afhankelijk van de huidige status van de klasse.

## Button 4 | Development

``` JavaScript
let development = document.querySelector('a:nth-of-type(4)');

development.addEventListener('click', scaleLink);

function scaleLink(event) {
  event.preventDefault(); 

  development.classList.add('scale-animation');

  setTimeout(function() {
    development.classList.remove('scale-animation');
  }, 1000); 
}
```
### Uitleg van de code

`let development = document.querySelector('a:nth-of-type(4)');`: Hier wordt het vierde <a>-element op de pagina geselecteerd. document.querySelector('a:nth-of-type(4)') zoekt naar het vierde anker <a>-element op de pagina.

`development.addEventListener('click', scaleLink);`: Er wordt een event listener toegevoegd aan het geselecteerde <a>-element voor het 'click'-event. Telkens wanneer er op dit element wordt geklikt, wordt de functie scaleLink uitgevoerd.

`function scaleLink(event) { ... }`: Dit is de functie die wordt uitgevoerd telkens wanneer er op het vierde <a>-element wordt geklikt. De event parameter bevat informatie over het klik-event.

`event.preventDefault();`: Dit voorkomt dat de standaardgedraging van de link wordt uitgevoerd wanneer erop wordt geklikt. In dit geval zal het voorkomen dat de link de pagina ververst of naar een andere locatie navigeert.

`development.classList.add('scale-animation');`: Hier wordt de klasse 'scale-animation' toegevoegd aan het geselecteerde <a>-element (development). Deze klasse wordt hoogstwaarschijnlijk gebruikt om een CSS-gebaseerde schaalanimatie toe te passen op het element.

`setTimeout(function() { ... }, 1000);`: Dit stukje code voert een functie uit na een vertraging van 1000 milliseconden (1 seconde). Binnen deze functie wordt de volgende regel code uitgevoerd na het verstrijken van die tijd.

`development.classList.remove('scale-animation');`: Na 1 seconde wordt de klasse 'scale-animation' verwijderd van het <a>-element (development). Dit zorgt ervoor dat de animatie wordt verwijderd, waardoor het element terugkeert naar zijn oorspronkelijke staat.

## Button 5 | Sprint 5

``` JavaScript
let sprint = document.querySelector("a:nth-of-type(5)")

sprint.addEventListener('mouseover', colorHandler)
sprint.addEventListener('animationend', colorHandler)

function colorHandler() {
  sprint.classList.toggle('color')
}
```

### Uitleg van de code

`let sprint = document.querySelector("a:nth-of-type(5)")`: Dit selecteert het vijfde <a>-element op de pagina met document.querySelector("a:nth-of-type(5)").

`sprint.addEventListener('mouseover', colorHandler)`: Er wordt een event listener toegevoegd aan het geselecteerde <a>-element voor het 'mouseover'-event. Telkens wanneer de muiscursor over dit element beweegt, wordt de functie colorHandler uitgevoerd.

`sprint.addEventListener('animationend', colorHandler)`: Er wordt nog een event listener toegevoegd aan hetzelfde <a>-element, maar deze keer wordt het 'animationend'-event gebruikt. Deze luisteraar reageert wanneer een CSS-animatie op het element eindigt. Als de animatie is voltooid, wordt de colorHandler-functie uitgevoerd.

`function colorHandler() { ... }`: Dit is de functie die wordt uitgevoerd wanneer een van de luisteraars wordt geactiveerd.

`sprint.classList.toggle('color')`: Binnen de colorHandler-functie wordt de klasse 'color' toegevoegd of verwijderd van het geselecteerde <a>-element (sprint). Als de klasse al aanwezig is, wordt deze verwijderd; als de klasse niet aanwezig is, wordt deze toegevoegd. Dit resulteert in een wisseling van de visuele stijl van het element telkens wanneer de muis erover beweegt of wanneer een CSS-animatie op het element eindigt.

## Button 6 | Fix

``` JavaScript

let fix = document.querySelector("a:nth-of-type(6)")

fix.addEventListener('click', rotateHandler)
fix.addEventListener('animationend', rotateHandler)

function rotateHandler() {
  fix.classList.toggle('rotate')
}

```
### Uitleg van de code

`let fix = document.querySelector("a:nth-of-type(6)")`: Dit selecteert het zesde <a>-element op de pagina met document.querySelector("a:nth-of-type(6)").

`fix.addEventListener('click', rotateHandler)`: Er wordt een event listener toegevoegd aan het geselecteerde <a>-element voor het 'click'-event. Telkens wanneer er op dit element wordt geklikt, wordt de functie rotateHandler uitgevoerd.

`fix.addEventListener('animationend', rotateHandler)`: Er wordt nog een event listener toegevoegd aan hetzelfde <a>-element, maar deze keer wordt het 'animationend'-event gebruikt. Deze luisteraar reageert wanneer een CSS-animatie op het element eindigt. Als de animatie is voltooid, wordt de rotateHandler-functie uitgevoerd.

`function rotateHandler() { ... }`: Dit is de functie die wordt uitgevoerd wanneer een van de luisteraars wordt geactiveerd.

`fix.classList.toggle('rotate')`: Binnen de rotateHandler-functie wordt de klasse 'rotate' toegevoegd of verwijderd van het geselecteerde <a>-element (fix). Als de klasse al aanwezig is, wordt deze verwijderd; als de klasse niet aanwezig is, wordt deze toegevoegd. Dit veroorzaakt een verandering in de visuele stijl van het element, waarschijnlijk een rotatie-effect.

## Button 7 | The

``` JavaScript

let the = document.querySelector("a:nth-of-type(7)")

the.addEventListener('click', fadeUpHandler)
the.addEventListener('animationend', fadeUpHandler)

function fadeUpHandler() {
  the.classList.toggle('fade-up')
}

```
### Uitleg van de code

`let the = document.querySelector("a:nth-of-type(7)")`: Dit selecteert het zevende <a>-element op de pagina met document.querySelector("a:nth-of-type(7)").

`the.addEventListener('click', fadeUpHandler)`: Er wordt een event listener toegevoegd aan het geselecteerde <a>-element voor het 'click'-event. Telkens wanneer erop wordt geklikt, wordt de functie fadeUpHandler uitgevoerd.

`the.addEventListener('animationend', fadeUpHandler)`: Er wordt nog een event listener toegevoegd aan hetzelfde <a>-element, maar deze keer wordt het 'animationend'-event gebruikt. Deze luisteraar reageert wanneer een CSS-animatie op het element eindigt. Als de animatie is voltooid, wordt de fadeUpHandler-functie uitgevoerd.

`function fadeUpHandler() { ... }`: Dit is de functie die wordt uitgevoerd wanneer een van de luisteraars wordt geactiveerd.

`the.classList.toggle('fade-up')`: Binnen de fadeUpHandler-functie wordt de klasse 'fade-up' toegevoegd of verwijderd van het geselecteerde <a>-element (the). Als de klasse al aanwezig is, wordt deze verwijderd; als de klasse niet aanwezig is, wordt deze toegevoegd. Dit veroorzaakt waarschijnlijk een fading-effect (vervagen) van het element, afhankelijk van de huidige status van de klasse.

## Button 8 | Flow

``` JavaScript

let flow = document.querySelector("a:nth-of-type(8)")

flow.addEventListener("click", function () {
  flow.classList.toggle("changeSize");
})

```
### Uitleg van de code

`let flow = document.querySelector("a:nth-of-type(8)")`: Dit selecteert het achtste <a>-element op de pagina met behulp van document.querySelector("a:nth-of-type(8)").

`flow.addEventListener("click", function () { ... })`: Er wordt een event listener toegevoegd aan het geselecteerde <a>-element voor het 'click'-event. Telkens wanneer erop wordt geklikt, wordt de functie die binnen de addEventListener staat uitgevoerd.

`flow.classList.toggle("changeSize")`: Binnen de functie die aan het click-event is gekoppeld, wordt de klasse 'changeSize' toegevoegd of verwijderd van het geselecteerde <a>-element (flow). Als de klasse al aanwezig is, wordt deze verwijderd; als de klasse niet aanwezig is, wordt deze toegevoegd. Dit zorgt waarschijnlijk voor een verandering in grootte (bijvoorbeeld vergroten of verkleinen) van het element, afhankelijk van de huidige status van de klasse.


## Button 9 | User

``` JavaScript
let user = document.querySelector("a:nth-of-type(9)")

//EventListener + functie toevoegen (classList)

user.addEventListener('click', pulseHandler)
user.addEventListener('animationend', pulseHandler)

function pulseHandler() {
  user.classList.toggle('pulse')
}

```

`let user = document.querySelector("a:nth-of-type(9)")`: Dit selecteert het negende <a>-element op de pagina met document.querySelector("a:nth-of-type(9)").

`user.addEventListener('click', pulseHandler)`: Er wordt een event listener toegevoegd aan het geselecteerde <a>-element voor het 'click'-event. Telkens wanneer erop wordt geklikt, wordt de functie pulseHandler uitgevoerd.

`user.addEventListener('animationend', pulseHandler)`: Er wordt nog een event listener toegevoegd aan hetzelfde <a>-element, maar deze keer wordt het 'animationend'-event gebruikt. Deze luisteraar reageert wanneer een CSS-animatie op het element eindigt. Als de animatie is voltooid, wordt de pulseHandler-functie uitgevoerd.

`function pulseHandler() { ... }`: Dit is de functie die wordt uitgevoerd wanneer een van de luisteraars wordt geactiveerd.

`user.classList.toggle('pulse')`: Binnen de pulseHandler-functie wordt de klasse 'pulse' toegevoegd of verwijderd van het geselecteerde <a>-element (user). Als de klasse al aanwezig is, wordt deze verwijderd; als de klasse niet aanwezig is, wordt deze toegevoegd. Dit veroorzaakt hoogstwaarschijnlijk een pulserend effect (bijvoorbeeld een continue verandering in grootte of kleur) van het element, afhankelijk van de huidige status van de klasse.

## Button 10 | Interface

``` JavaScript

let pressTimer;
const interface = document.querySelector('a:nth-of-type(10)');

window.addEventListener('load', () => {
  interface.focus();
});

interface.addEventListener('keydown', (event) => {
  if (event.key === 'x') {
    pressTimer = setTimeout(() => {
      interface.classList.add('scaled');
    }, 5000);
  }
});

interface.addEventListener('keyup', (event) => {
  if (event.key === 'x') {
    clearTimeout(pressTimer);
    interface.classList.remove('scaled');
  }
});

```

### Uitleg van de code

**Elementselectie**:
Het geselecteerde element wordt vastgelegd met document.querySelector('a:nth-of-type(10)'). Dit selecteert het tiende <a>-element op de pagina.

**Focus bij laden van de pagina**:
Wanneer de pagina wordt geladen `(window.addEventListener('load', ...))`, wordt de focus automatisch naar het geselecteerde element verplaatst. Dit betekent dat dit element onmiddellijk gebruiksklaar is voor interactie zonder dat de gebruiker het handmatig hoeft te selecteren.

**Event listeners voor toetsaanslagen**:

`interface.addEventListener('keydown', ...)` luistert naar het indrukken van toetsen binnen het geselecteerde element.
`interface.addEventListener('keyup', ...)` luistert naar het loslaten van toetsen binnen het geselecteerde element.

**Functionaliteit bij toetsaanslagen**:

Wanneer de toets 'x' wordt ingedrukt (keydown), wordt er een timer gestart met `setTimeout`. Als 'x' vijf seconden lang ingedrukt blijft, wordt er een klasse genaamd `'scaled'` toegevoegd aan het element.
Als de toets 'x' wordt losgelaten voordat de vijf seconden voorbij zijn (keyup), wordt de timer geannuleerd met `clearTimeout`. Hierdoor wordt het toevoegen van de klasse 'scaled' geannuleerd en wordt deze verwijderd, waardoor de visuele verandering die na vijf seconden zou optreden, wordt teruggedraaid.
