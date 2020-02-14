<details>
<summary> SVG hover :not(:hover) </summary>

### Hoe ik begon 

De titel vakjes zijn svg rects. Deze heb ik in dit online programmatje gemaakt https://editor.method.ac/
Het kwam met allemaal ID's. Deze heb ik er afgehaald en heb ik de rects geselecteerd door deze selector (https://css-tricks.com/almanac/selectors/n/nth-of-type/)
```css
rect:nth-of-type(1n)
```

De basis styling die op de rect's zaten in html heb ik in css gezet. Nu pak ik alle rect's en daaronder heb ik per rect een andere x en y aangegeven zodat de positie van elke rect anders is. 
```css
body > header rect {
  width: 270px;
  height: 120px;
  stroke: var(--black);
  stroke-width: var(--thinStroke);
  fill:var(--white);
}

body > header rect:nth-of-type(1n) {
  y: 1em;
  x: 0.5em;
}

body > header rect:nth-of-type(2n) {
  y: 5em;
  x: 4.5em;
}

body > header rect:nth-of-type(3n) {
  y: 3em;
  x: 2.5em;
}
```

![Schermafbeelding 2020-02-06 om 15 28 07](https://user-images.githubusercontent.com/45541885/73945948-6a8c7a00-48f5-11ea-8300-7a1ed80f236d.png)

### Animatie op de hover
Ik heb er ook een hover overheen gezet die de fill aanpast. En met een :not(:hover) zorg ik er weer voor dat er een animatie gestart word zodra er geen hover op zit. Dit vind ik heel leuk en geeft ook een leuk effect!

Ik had het ook op kunnen lossen door de :not(:hover) niet te gebruiken en een delay op de normale hover te zetten. Dit had ik ook geprobeerd maar ik wilde juist dat de animatie alleen begon als ik van het element af hoverde. 

```css
nav path:nth-of-type(1n):hover {
  fill: var(--pink);
}

nav path:nth-of-type(1n):not(:hover) {
  animation-duration: 10s;
  animation-name: pinkToBlack;
}

@keyframes pinkToBlack {
  from {fill: var(--pink);
        color: var(--pink);
  }
  to {fill: var(--black);}
}
```
</details>

<details> 
<summary> Achtergrond met svg elementen </summary>
### Een patroon van svg
Hier heb ik het voorbeeld van: https://css-tricks.com/snippets/svg/svg-patterns/

Ik wilde een achtergrond maken met svg circles waarbij elke circle een kleur krijgt als je eroverheen hoverd. Helaas lukt het hoveren niet maar ik wil wel even laten zien hoe je een svg achtergrond maakt.  

Deze code is niet heen netjes maar je maakt in svg een pattern met 1 circle erin. Dan maak je daaronder een rect. In de rect zet je fill op het patroon wat je daarboven hebt gemaakt en nu word de rect gevuld met cirkels.  
```html 
<svg width="300px" height="300px">
	<pattern id="pattern-circles" x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse">
		<circle cx="20" cy="20" r="15"  />
	</pattern>
	<rect x="0" y="0" width="300px" height="300px" fill="url(#pattern-circles)" />
</svg>
```
![Schermafbeelding 2020-02-06 om 11 53 01](https://user-images.githubusercontent.com/45541885/73938280-39a54880-48e7-11ea-90b9-10c3088afa88.png)

### Waarom werkt de hover niet?
Het werkt niet omdat het patroon in de rect word gekopieerd. Je kan de cirkel in de patroon niet met je muis aanspreken omdat het eigelijk maar 1 cirkel is. Ook al lijkt dat niet zo. Zo ziet het er in de inspector uit: 

![Schermafbeelding 2020-02-14 om 11 44 06](https://user-images.githubusercontent.com/45541885/74524550-87d9cd80-4f1f-11ea-8c41-76067eefe606.png)
</details> 

