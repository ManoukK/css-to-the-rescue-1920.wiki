### Mijn opzet
De html die ik gebruik heb ik van de gihub cmd minor. Het is een menu kaart. De items op de kaart zelf heb ik aangepast naar dingen die ik zelf leuk vind. Ik heb nu vier categorieën. Voorgerechten, Pizza's, spaghetti en toetjes. Eerst ben ik begonnen met de titel. 

### De titel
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

### Achtergrond met svg elementen

```html 
<svg width="300px" height="300px">
	<pattern id="pattern-circles" x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse">
		<circle cx="20" cy="20" r="15"  />
	</pattern>
	<rect x="0" y="0" width="300px" height="300px" fill="url(#pattern-circles)" />
</svg>
```

![Schermafbeelding 2020-02-06 om 11 53 01](https://user-images.githubusercontent.com/45541885/73938280-39a54880-48e7-11ea-90b9-10c3088afa88.png)



### SVG 

### Hover animatie

