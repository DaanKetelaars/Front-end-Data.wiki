Intro in D3 en een live coding sessie stond deze keer op het programma. Robert ging met ons even door de basics van D3 en gaf ons nog meer uitleg over D3 in een live coding session. Hij had ons een tutorial getoond waar iemand aan de slag ging met een simpele bar chart. Hierna was het aan ons om dit ook te integreren in onze omgeving. Later ook met onze eigen dataset. 

De bar chart tutorial 👉 [D3 Tutorial](https://www.sgratzl.com/d3tutorial/)

Verder heeft hij dus ons ook meegenomen door de basics van D3. Dit via het platform Observable, waar de ontwikkelaar van D3 een paar artikelen heeft staan met alle basics van de library. 

Lijst met artikelen 👉 [Observable D3](https://observablehq.com/collection/@d3/learn-d3)

Het werd zo wel wat duidelijker, maar het bleef nog wel wat vaag. Het is een nieuwe library die je leert, dus het is altijd even wennen. Ik zag wel wat dingen die mij van andere libraries ook bekend waren. Ik vond het wel een beetje lijken op ThreeJS, daar werk je dan meer met 
```html
<canvas></canvas>
``` 
en hier meer met 
```html
<svg></svg>
``` 
Toch het tekenen van de vormen was wel duidelijk en het aanmaken van het "canvas" waar je visualisatie uiteindelijk zal leven. Het gehele update, enter en exit patroon is ook nog wat vaag. Met update kun je natuurlijk je dataset updaten, zo kun je met filters gemakkelijk je data visualisatie laten veranderen. Allemaal op basis van de interactie van de gebruiker. Nou exit is wel voor de hand liggend, dit removed items en elementen. Dus stel je filtert iets, dan zorgt exit ervoor dat je elementen kan removen die niet meer nodig zijn.

Even visueel:
Als je deze datasets hebt
```javascript
datset1 = [{
        "name": "test",
        "value": 24
    },
    {
        "name": "test",
        "value": 38
    },
    {
        "name": "test3",
        "value": 59
    }
]
```
en
```javascript
datset2 = [{
        "name": "leuk",
        "value": "Londen"
    },
    {
        "name": "leuk2",
        "value": "Amsterdam"
    },
    {
        "name": "leuk3",
        value: "Madrid"
    }
]
```
Dan kun je filteren tussen deze 2. Je kan een knop of dropdown toevoegen met dataset 1 en dataset 2. Als je dan 1 van die 2 aanklikt, kun je met update, enter en exit ervoor zorgen dat de juist data getoond wordt, alles ge-update en oude content verwijderd wordt.

Super handig natuurlijk, maar één ding, wat doet enter nou? .enter() zorgt voor de samenvoeging van data en elementen. Hieronder het voorbeeld van D3.
```javascript
.join(
  function(enter) {
    return enter.append('circle');
  }
)
```
en hier een korte uitleg die voor mij verhelderend was over de .enter() function.

_.enter() creates the initial join of data to elements, creating one circle element for every data element in the array._

bron 👉 [http://bl.ocks.org/alansmithy/e984477a741bc56db5a5](http://bl.ocks.org/alansmithy/e984477a741bc56db5a5)


Dat dus even kort over .enter(), .update() en .exit(). Nu is er nog 1 element die wel belangrijk is in D3. Dit is de .join() function. Deze is vrij nieuw in D3, maar met .join() kun je nog makkelijker gebruik maken van enter, exit en update. Hier op observable wordt goed uitgelegd hoe je dan .join() kan gebruiken als function met daarbinnen de enter, exit en update.

[https://observablehq.com/@d3/selection-join](https://observablehq.com/@d3/selection-join)

Zelf vind ik .join() wel te begrijpen, maar het implementeren ervan is nog vrij lastig. Ik heb uiteindelijk ook niet super veel gedaan deze dag met de bar chart, wel wat lopen kloten met de code en proberen te begrijpen wat er gebeurt. Alleen schoot dit op dat moment nog niet helemaal op...😬 
[Daan bar chart](https://codepen.io/daanketelaars/pen/GRvGZOP?editors=1010)