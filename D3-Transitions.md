Transitions met D3. Dat stond vandaag (11-11-2021) op het programma. Voor mijn mede brabo's, ook wel de start van carnval. Nou goed, Robert zou vandaag laten zien hoe je .join kan gebruiken om zo animaties te koppelen aan je visualisatie. Dit maakt een statische visualisatie natuurlijk veel interessanter en meer aantrekkelijker om naar te kijken. Hoe gaat dit dan in zijn werking?

👉 [https://www.d3indepth.com/transitions/](https://www.d3indepth.com/transitions/)

Het is belangrijk dat je bij transitions ofwel animaties eerst de .transition() function koppelt voordat je van alles gaat doen. Het chainen moet dus wel in de juiste volgorde. Je kan daarna dan met .attr(), .style(), .ease(), .delay() en nog veel meer functies je transition bouwen. Hiervoor kun je ook de .join() function gebruiken en later zelfs de update, exit en enter functies hieraan koppelen.

Even een voorbeeldje van een basis opzet voor een transition, direct van de pagina die ik bovenin gelinkt heb

```javascript
d3.select('svg')
  .selectAll('circle')
  .data(data)
  .join('circle')
  .attr('cy', 50)
  .attr('r', 40)
  .transition()
  .duration(2000)
  .attr('cx', function(d) {
    return d;
  });
```

Zoals je kan zien wordt de svg geselecteerd en daarna via de join functie kun je elementen gaan toevoegen. In dit voorbeeld een **"circle"**. Met de attr maak je de circle af en daarna kun je met de transition function beginnen. Voordat je gaat bepalen wat de circle gaat doen op de animatie voeg je altijd eerst de .delay en .ease functie toe. Als dit gedaan is dan kun je met kleine functions, zoals hier ook gebeurd de cirkel animeren.

Dan krijg je dus dit
Live voorbeeld 👉 [https://codepen.io/pen/](https://codepen.io/pen/)

Later kun je dan de exit, update en enter functies toevoegen. Ook op die functies wil je dat er een animatie plaats vindt. Het mooie is dat je gebruik maakt van de .join waardoor het combineren van deze 3 functies gemakkelijker is.

```javascript
d3.select('svg')
  .selectAll('circle')
  .data(data)
  .join(
    function(enter) { ... },
    function(update) { ... },
    function(exit) { ... }
  )
  .transition()
  .attr('cx', function(d) {
    return d;
  })
  .style('opacity', 0.75);
```

Zoals je kan zien kun je echt ver gaan met transitions, je kan ook meerdere transitions toevoegen en zo blijf je niet beperkt. Het is ook niet super ingewikkeld, misschien het schrijven van de functies wat je precies wil animeren. Dat kan soms nog wel een gedoe zijn.