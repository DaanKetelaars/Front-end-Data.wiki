Vandaag **(08-11-2021)** zijn we begonnen met SVG en een korte intro in D3. D3 is een data-drive javascript library. Hiermee kun je interactive grafische weergave van data maken in je browser. Zo kun je gebruikers een nog betere ervaring geven en ook een nog beter beeld geven van de weergegeven data. Voordat we met D3 aan de gang gaan, is het eerst even oefenen met SVG. SVG is namelijk key voor de grafische grafieken die je wil maken in D3. SVG blijft namelijk pixel perfect als je inzoomt, zo gebruikt Google maps ook SVG voor hun maps. Dus als je inzoomt blijft de kwaliteit helder en duidelijk. 

Zelf ben ik aan de slag gegaan in codepen om even met SVG te spelen en CSS animaties. Ook iets wat je later kan koppelen aan D3, css animaties. Inplaats van een simpele circle of rectangle, heb ik gekozen voor een polygon. Toch net even wat lastiger en ben vooral benieuwd hoe de polygon precies in elkaar steekt. Helemaal omdat deze niet met zo duidelijk als de rect en circle met X & Y as werken. Nee, de polygon gebruikt points. Na paar minuutjes was ik er wel achter hoe dit werkt en waar de points voor staan. Ik had gekozen voor een hexagon, deze heeft 6 hoeken. Hierdoor krijg je 12 points, 2 per hoek. Deze staan dan weer wel voor de X & Y axis. Nou is dit niet duidelijk aan gegeven zoals bij andere shapes. Maar vaak is het wel dat het start bij eerst de X-axis en dan de Y-axis.

Nou goed, ik ben aan de slag gegaan in codepen zoals ik aangaf. Ik heb hier mijn SVG aangemaakt en later met wat simpele CSS een animatie toegevoegd. Hieronder kun je zien dat mijn SVG bestaat uit wat cijfertjes en daarbinnen staat mijn polygon. De poylgon bestaat weer uit points en wat inline SVG styling. Wat is nou die viewbox? Viewbox is heel simpel gezegd, de viewport van de SVG. Dit zijn de parameters van die je meegeeft aan de viewbox <min-x> <min-y> <width> <height>. Voor de rest kun je nog je svg een eigen hight en width meegegeven.
```svg
<svg viewBox="0 0 100 100" width="50" height="50">
  <polygon points="50 1 95 25 95 75 50 99 5 75 5 25" fill="yellow" stroke="black" strok-width="1">
  </polygon>
</svg>
```

Later heb ik deze animatie aangemaakt doormiddel van keyframes en gekoppeld aan mijn <svg> element.

```css
@keyframes spin {
  0% {
    transform: rotate(0deg);
    filter: blur(0rem);
    margin-left: -100%;
  }
  50% {
     filter: blur(.05rem);
  }
  100% {
    transform: rotate(360deg);
    filter: blur(0rem);
    margin-left: 0%;
  }
}
```
```css
svg {
  display: flex;
  justify-content: center;
  align-items: center;
  animation-name: spin;
  animation-duration: 1s;
  animation-delay: 0.5s;
  animation-iteration-count: infinite;
  animation-timing-function: cubic-bezier(0.94, 0.03, 0.14, 0.98);
}
```

Uiteindelijk zou er een soort throw animatie uit moeten komen. Het is best wel te doen dit, je moet alleen even weten van de SVG waar de parameters voor staan. En natuurlijk als je nog geen kennis hebt van CSS animatie dan is dit ook nog even een probleempje. 

Om het resultaat te zien van mijn code kun je hier de codepen bekijken
👉 https://codepen.io/daanketelaars/pen/dyzevPX?editors=1100
