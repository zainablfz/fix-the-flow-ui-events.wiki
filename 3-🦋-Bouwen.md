## Button 1 | Frontend

``` JavaScript

let frontend = document.querySelector('a:nth-of-type(1)')

frontend.addEventListener ('click', colorchange)
function colorchange(){
  console.log("button clicked");

frontend.classList.toggle('color');
}


```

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

## Button 3 | &

``` JavaScript

let and = document.querySelector('a:nth-of-type(3)')

and.addEventListener('mouseover', turnaround)
function turnaround(){
  console.log("draaie")
  and.classList.toggle('turnaround')
}

```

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

## Button 5 | Sprint 5

``` JavaScript
let sprint = document.querySelector("a:nth-of-type(5)")

sprint.addEventListener('mouseover', colorHandler)
sprint.addEventListener('animationend', colorHandler)

function colorHandler() {
  sprint.classList.toggle('color')
}
```

## Button 6 | Fix

``` JavaScript

let fix = document.querySelector("a:nth-of-type(6)")

fix.addEventListener('click', rotateHandler)
fix.addEventListener('animationend', rotateHandler)

function rotateHandler() {
  fix.classList.toggle('rotate')
}

```

## Button 7 | The

``` JavaScript

let the = document.querySelector("a:nth-of-type(7)")

the.addEventListener('click', fadeUpHandler)
the.addEventListener('animationend', fadeUpHandler)

function fadeUpHandler() {
  the.classList.toggle('fade-up')
}

```

## Button 8 | Flow

``` JavaScript

let flow = document.querySelector("a:nth-of-type(8)")

flow.addEventListener("click", function () {
  flow.classList.toggle("changeSize");
})

```

## Button 9 | Interface

``` JavaScript
let user = document.querySelector("a:nth-of-type(9)")

//EventListener + functie toevoegen (classList)

user.addEventListener('click', pulseHandler)
user.addEventListener('animationend', pulseHandler)

function pulseHandler() {
  user.classList.toggle('pulse')
}

```

## Button 10 | Events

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
