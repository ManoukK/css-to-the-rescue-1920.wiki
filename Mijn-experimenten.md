<details>
<summary>SVG hover :not(:hover) </summary>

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
<summary>Achtergrond met svg elementen </summary>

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

<details> 
<summary>SVG text pattern </summary>

### Een patroon voor de fill van een text
Ik wilde een foto die de text zou vullen. Dit effect had ik hier gevonden: https://codepen.io/yoksel/full/fsdbu/ 

De code lijkt heel erg op het patroon. In mijn pattern maak ik een image die dus de image aanmaakt die ik wil hebben als achtergrond. Vervolgens maak ik een text en zet ik de fill op de pattern/image. Je zou ook een patroon kunnen maken zoals ik hierboven heb gedaan en deze als een fill van een text meegeven. 

Voor het gemak heb ik even alle styling in de html gezet. 
```css
	<svg width="300px" height="300px">
		<pattern id="pattern-circles" x="0" y="0" width="300px" height="300px" patternUnits="userSpaceOnUse">
			<image href="/img/borrelplank.jpg" width="300px" height="300px" ></image>
		</pattern>
		<text x="0" y="170" fill="url(#pattern-circles)" font-size="100">Hallo!</text>
	</svg>
```

De text ziet er nu zo uit: 

![Schermafbeelding 2020-02-14 om 12 06 26](https://user-images.githubusercontent.com/45541885/74526202-26b3f900-4f23-11ea-994c-97e366e19a59.png)
</details>

<details> 
<summary>Background clip</summary> 

### Background clip met tekst en img

Dit idee kreeg ik van Vasilis toen ik met hem over dit idee praatte.
Hier word uitgelegd hoe dat werk, ook met tekst https://css-tricks.com/almanac/properties/b/background-clip/ daar heb ik veel aan gehad!

Zoals het effect hierboven met de text en svg wilde ik dit toch proberen zonder svg. Dat heb ik op deze manier gedaan. Eerst geef ik aan alle teksten binnen de article aan dat de achtergrond img bieten salade moet zijn. 

En vervolgens om dit effect te creëren zet ik de color op transparant en gebruik ik background-clip met text zodat de teksten een soort mask krijgen met daarin de foto. Eigenlijk word de achtergrond en de teksten omgedraaid en krijgt de achtergrond de vorm van de tekst. 

De achtergrond foto kan je wel gewoon stijlen zoals ik dat heb gedaan met cover en position center. 
``` css
section:nth-of-type(1) div:nth-of-type(1) > article > *{
  background-image: url("/img/bietensalade.jpg");
}

section article > * {
  font-size: 1.5em;
  font-weight: 900;
  background-size: cover;
  background-position: center;
  color: transparent;
  -webkit-background-clip: text;
}
```
De teksten zien er nu zo uit: 

![Schermafbeelding 2020-02-14 om 13 02 11](https://user-images.githubusercontent.com/45541885/74530411-3c78ec80-4f2a-11ea-847a-085faaf5ba20.png)

Het nadeel wel hieraan is dat de foto voor elke tekst weer opnieuw erin gezet word (elke tekst heeft zijn eigen achtergrond met een foto) waardoor de achtergrond foto niet lekker overloopt op verschillende teksten. Dat is hier ook goed te zien. Bij svg heb je dat niet. Toch vind ik dit niet storend en ik heb veel tijd bespaard met deze functie. Anders moest ik overal svg'tjes van maken met een pattern en tekst erin. 

### Hover state
Als je over het kaartje heen hovert heb ik dat de tekst nu wit word en de achtergrond word veranderd naar het eten. Dit was niet heel moeilijk om te doen maar wil het wel even laten zien

```css
section:nth-of-type(1) div:nth-of-type(1):hover > article {
  background-image: url("/img/bietensalade.jpg");
}

section div:hover > article > * {
  color: var(--white);
}

```
Met hover ziet het er dan zo uit, wat ik heel leuk vond!

![Schermafbeelding 2020-02-14 om 13 04 56](https://user-images.githubusercontent.com/45541885/74530565-a09bb080-4f2a-11ea-96fe-2ce7908a306b.png)
</details> 

<details>
<summary>Cursor styling</summary>

### Cursor styling met emoji

Toen ik door de almanac aan het scrollen was, zag ik dat je ook je cursor kan stijlen: https://css-tricks.com/almanac/properties/c/cursor/

Dit wilde ik ook heel graag toepassen. Ik kreeg het idee om emoji's te gebruiken, zoals ze dat ook doen in het voorbeeld. Ik wilde dat je per section een emoji krijgt als cursor die aanslaat op het onderwerp van de section. Voor de cursor kan je alleen gebruik maken van png.

Hier haalde ik de emoji's vandaan: http://getemoji.com/ 

Dit is de code die ik ervoor heb geschreven en dat 4 keer, voor elke section een andere cursor. Auto achter de bron zorgt voor een fallback. Ik heb dit op auto gezet zodat de cursor dan weer normaal functioneert
```css
section:nth-of-type(1):hover{
  cursor: url("/img/cursorSoup.png"), auto;
}
```
Helaas kan ik er geen screenshot van maken dus als je dat wilt zien zou je de site moeten bekijken. 

### Cursor styling met animatie
Ik zag ook dat je de cursor uit kan zetten door cursor: hidden. Misschien wil ik hier ook wat mee doen maar ik zag ook dat je de cursor kan animeren, wat mij misschien nog leuker lijkt!
- https://codepen.io/Jan-Timon/pen/amkLWL
- https://css-tricks.com/forums/topic/animated-cursor/
</details>

<details>
<summary>Flexbox</summary>

### Flexbox voor een responsive design

Voor mijn site wilde ik gebruik maken van flexbox. Ik zat hier heel lang mee te puzzelen omdat het soms best vaag kan werken. 

Ik dacht eerst dat ik op de articles zelf de display: flex moest plaatsen maar blijkbaar werkt het zo dat je flex in de parent moet zetten van waar jij flex op toe wilt passen. Dus ik had om alle articles een dic geplaatst. Nu werkte het nog niet omdat de articles block elementen zijn waardoor ze automatisch onder elkaar komen te staan. Dus moest ik ook nog display: inline-block gebruiken. 

```css
section > div {
  display: flex;
  display: inline-block;
}
```
#### Zonder display: inline-block
![Schermafbeelding 2020-02-14 om 13 31 20](https://user-images.githubusercontent.com/45541885/74531966-59afba00-4f2e-11ea-9b89-a6918502aaeb.png)

#### Met display: inline-block
![Schermafbeelding 2020-02-14 om 13 31 05](https://user-images.githubusercontent.com/45541885/74531967-5b797d80-4f2e-11ea-9a8e-f05942f1f285.png)

Dit wist ik allemaal niet meer vooral omdat we bij blok web met grid moesten werken dus ik ben wel blij dat ik dit heb toegepast. 
</details>

<details>
<summary>Letter spacing</summary>

### Letter spacing
Ik kwam via de almanac er ook achter dat je ook de letter spacing kan aanpassen van tekst. Dit vond ik een leuke kleine toevoeging om hiermee te spelen. https://css-tricks.com/almanac/properties/l/letter-spacing/

Deze proportie is vrij simpel. Je kan het aantal ruimte tussen elke letter aangeven en dan word dat gedaan. Je kan plus waardes maar ook min waardes meegeven. 
```css
letter-spacing: 0.20em;
```

![Schermafbeelding 2020-02-14 om 13 46 38](https://user-images.githubusercontent.com/45541885/74533673-5f0f0380-4f32-11ea-85eb-5ba3e9d72ce0.png)

![Schermafbeelding 2020-02-14 om 13 46 32](https://user-images.githubusercontent.com/45541885/74533660-59b1b900-4f32-11ea-9e01-e7169d937ca2.png)


Toen ik dit ontdekte leek het mij ook heel leuk om daar een animatie van te maken die heen en weer beweegt. Ik heb een aantal animaties gemaakt die ik leuk vond om te proberen. De animaties zijn best houterig dus daar moet ik later nog even naar kijken!

Hier roep ik de animatie aan. Door alternate te gebruiken gaat de animatie niet van 0 naar 100 en vervolgens weer naar 0 maar dan gaat de animatie van 0 naar 100 en dan van 100 weer naar 0.
```css
header:last-of-type:hover h2 {
  text-align: center;
  animation: letterspacing 3s infinite alternate;
}
```

Dit zijn de animaties die ik heb geprobeerd:

#### Een liniare animatie
```css
@keyframes letterspacing {
  from {letter-spacing: -0.63em;}
  to {letter-spacing: 0.20em;}
}
```

#### Een liniare animatie (proberen te maken zonder alternate)
```css
@keyframes letterspacing {
  0% {letter-spacing: 0em;}
  45% {letter-spacing: -0.63em;}
  100% {letter-spacing: 0.20em;}
}
```

#### Een puls effect
```css
@keyframes letterspacing {
  0% {letter-spacing: -0.63em;}
  10% {letter-spacing: -0.43em;}
  20% {letter-spacing: -0.63em;}

  70% {letter-spacing: 0.20em;}
  90% {letter-spacing: 0.10em;}
  100% {letter-spacing: 0.20em;}
}
```

De laatste heb ik in mijn code gehouden
</details>

<details>
<summary>Card flip effect</summary> 

### Card flip effect animatie

Hier vond ik het card flip effect: https://css-tricks.com/almanac/properties/b/backface-visibility/ en dat wilde ik graag zelf proberen! Deze site hielp me verder met het effect: https://www.w3schools.com/howto/howto_css_flip_card.asp

Ik had eerst het probleem dat mijn tekst ook in spiegelbeeld kwam te staan en met deze link had ik dat op gelost: https://stackoverflow.com/questions/3433641/flipping-inverting-mirroring-text-using-css-only Dat was ook echt 1 regel code
```css
transform: scaleX(-1);
```

Deze card flip effect had ik eerst op mijn articles zelf gezet. Hierdoor werd het effect wel heel trippy en werkte het niet helemaal lekker maar ik dacht dat het door de muis of iets kwam. Toen ik beter naar het voorbeeld ging kijken zag ik dat je een div om de article heen moet zetten om het effect goed te krijgen. Als je over de div hovert word de animatie op de article geactiveerd. Nu ik dit weet begrijp ik de fout ook die ik eerst maakte en waarom het zo reageerde. 

Zo ziet nu de animatie eruit. Ik gebruik webkit omdat als ik het zonder doe word het niet getoond in chrome. 

De transform zorgt ervoor dat de article op de y as 180 gedraaid word. Backface-visibility zorgt ervoor dat de achterkant nog zichtbaar is. Dit wil ik omdat ik de tekst, de borders en de image nog wel wil zien. 

```css
section:nth-of-type(1) div:hover > article {
  -webkit-transform: rotateY(180deg);
  -webkit-backface-visibility: visible;
  -webkit-transition: 1s;
} 

section:nth-of-type(1) div:hover article > * {
  transform: scaleX(-1);
}
```
Het is moeilijk om hiervan een screenshot te maken dus om deze animatie te zien raad ik je aan om naar mijn site te gaan.
</details>

<details>
<summary>Backdrop filters</summary>

### Onnodige backdrop filters toevoegen
Ik kwam er ook achter dat je de achtergond van een element een filter kan geven die doorschijnt op het element wat eronder ligt. Hier word het goed laten zien met voorbeelden erbij: https://css-tricks.com/almanac/properties/b/backdrop-filter/

Dit wilde ik ook zeker proberen omdat het het gewoon grappig vond! Dus nu heb ik in 1 section voor elk tekst element een achtergrond filter toegepast:
```css
section:nth-of-type(2) div:nth-of-type(1):hover > article > * {
  backdrop-filter: hue-rotate(290deg);
}

section:nth-of-type(2) div:nth-of-type(2):hover > article > * {
  backdrop-filter: saturate(20);
}

section:nth-of-type(2) div:nth-of-type(3):hover > article > * {
  backdrop-filter: invert(1);
}

section:nth-of-type(2) div:nth-of-type(4):hover > article > * {
  backdrop-filter: blur(10px);
}

section:nth-of-type(2) div:nth-of-type(5):hover > article > * {
  backdrop-filter: grayscale(1);
}
```

Dit zijn de verschillende effecten:

![Schermafbeelding 2020-02-14 om 14 39 05](https://user-images.githubusercontent.com/45541885/74536183-d5623480-4f37-11ea-81f8-da2a10884219.png)
![Schermafbeelding 2020-02-14 om 14 39 11](https://user-images.githubusercontent.com/45541885/74536190-d85d2500-4f37-11ea-9b67-765b3b08487e.png)
![Schermafbeelding 2020-02-14 om 14 39 15](https://user-images.githubusercontent.com/45541885/74536199-dabf7f00-4f37-11ea-8480-31c11deec75a.png)
![Schermafbeelding 2020-02-14 om 14 39 20](https://user-images.githubusercontent.com/45541885/74536206-deeb9c80-4f37-11ea-94e4-28992f401075.png)
![Schermafbeelding 2020-02-14 om 14 39 25](https://user-images.githubusercontent.com/45541885/74536207-deeb9c80-4f37-11ea-8438-77a05d87793f.png)
</details>

<details>
<summary>Custom scrollbar</summary>

### Custom scrollbar met kleur of foto's!
Weer via de almanac kwam ik erachter dat je ook de scrollbar kon aanpassen. Hier heb ik ook mee gespeeld. In de vakantie wil ik nog passende afbeeldingen maken die ik erin kan zetten. 

Omdat de scrollbar geen html is, spreek je het in je css iets anders aan dan normaal. 

Dit is mijn uiteindelijke code:

Hiermee kan je de grootte aanpassen van je scrollbar. Je definieert hier dan ook de hele scrollbar.
```css
::-webkit-scrollbar {
  width: 30px;
}
```

Hier spreek je de balk van de scrollbar aan, de achtergrond van de bar. Je kan hier kleuren aangeven maar ook foto's. Met de box-shadow (inset) geef je de bar een 3d effect. Dit heb ik later niet nodig maar ik heb het er nu even op gelaten.
```css
::-webkit-scrollbar-track {
  box-shadow: inset 0 0 6px rgba(0, 0, 0, 0.3);
  border-radius: 50px;
  background-image: url("/img/borrelplank.jpg");
}
```

Op deze manier spreek je het balkje aan wat bij elke scroll meebeweegt. Dat heet blijkbaar een thumb. Ook hier kan je kleuren en foto's in plaatsen. 
```css
::-webkit-scrollbar-thumb {
  border-radius: 50px;
  background-image: url("/img/bietensalade.jpg");
  background-size: cover;
}
```

De scrollbar luistert ook naar hover. Dat wist ik helemaal niet maar hier ga ik zeker wat mee doen. Om te testen had ik er een gradient op gezet om te testen hoe het werkt met kleuren. 
```css
::-webkit-scrollbar-thumb:hover {
  background-image: radial-gradient(
    #f886a8 20%,
    #fe8d6f 30%,
    #fdc453 40%,
    #dfdd6c 50%,
    #a0dde0 60%,
    white 70%
  )
}
```
Op dit moment ziet mijn scrollbar er zo uit. Het is nog niet heel mooi maar ik wilde alles even testen met foto's en kleuren. 

#### Zonder hover
![Schermafbeelding 2020-02-14 om 15 33 22](https://user-images.githubusercontent.com/45541885/74540034-5cff7180-4f3f-11ea-9f52-1fb429bdfc8f.png)

#### Met hover 
![Schermafbeelding 2020-02-14 om 15 33 54](https://user-images.githubusercontent.com/45541885/74540076-70124180-4f3f-11ea-880f-d111460db262.png)
</details>

<details> 
<summary>Bubbel animatie met svg</summary>

### (Mislukte) bubbel animatie
Ik kwam deze bubbel animatie tegen en wilde het graag ook proberen https://codepen.io/matchboxhero/pen/LzdgOv?editors=1100
Helaas is het helemaal niet gelukt. Ik snapte op een gegeven moment helemaal niet meer waar ik mee bezig was en als ik wat probeerde deed css weer iets wat ik niet verwachtte. 

Eerst had ik in html de structuur nagemaakt 
```html
<svg>
	<g>
		<g transform="translate(0 900)">
			<circle/>
		</g>
	</g>

	<g>
		<g transform="translate(0 900)">
			<circle/>
		</g>
	</g>

	<g>	
		<g transform="translate(0 900)">		
			<circle/>
		</g>
	</g>

	<g>
		<g transform="translate(0 900)">
			<circle/>
		</g>
	</g>
</svg> 
```

Vervolgens ben ik verder gegaan in css. Ik had de animatie gepakt en deze in keyframes gezet. 
```css
@keyframes up {
  0% {
    opacity: 0;
  }
  10%, 90% {
    opacity: 1;
  }
  100% {
    opacity: 0;
    transform: translateY(-10px);
  }
}
```

Daarna zorgde ik ervoor dat de svg goed stond in de html
```css
body > svg {
  background-color: var(--blue);
  width: 100%;
  height: 3em;
  position: absolute;
  margin: -3.3em 0em 0em -3.5em;
}
```

Daarna ging ik alle cirkels een waarde meegeven. Ik denk dat het hier mis is gegaan.
```css
body > svg > g:nth-of-type(1) circle:nth-of-type(1) {
  cx: 50;
  cy: 25;
  r: 8;
}

body > svg > g:nth-of-type(1) circle:nth-of-type(2) {
  cx: 10;
  cy: 25;
  r: 10;
}

body > svg > g:nth-of-type(1) circle:nth-of-type(3) {
  cx: 1;
  cy: 25;
  r: 3;
}

body > svg > g:nth-of-type(1) circle:nth-of-type(4) {
  cx: 20;
  cy: 25;
  r: 20;
}
```

Het gekke is, is dat het wel lukte met 1 cirkel. Ik kreeg ook animatie alleen wanneer ik een extra cirkel toevoegde ging het mis. Eerst zaten de twee cirkels op elkaar waardoor je eigenlijk weer 1 cirkel zag. Als ik de tweede wilde verschuiven gebeurde er niks. Wat ik ook probeerde niks veranderde. 

Ik heb ook alles los proberen te stijlen en dit gaf ook geen effect. 

```css
body > svg > g:nth-of-type(1) circle {
  stroke: var(--white);
  stroke-width: var(--thinStroke);
  fill: none;
  cx: 35px; 
  cy: 35px;
  r: 10px;
} 

body > svg g:nth-of-type(2) circle {
  stroke: var(--white);
  stroke-width: var(--thinStroke);
  fill: none;
  cx: 15px; 
  cy: 15px;
  r: 5px;
}
```

Op de g moest ik de animatie zetten. Mijn eerste fout was dat ik dat deed op de cirkels maar zelfs als ik dit aanpaste gebeurde er nog steeds niks. 

Toen heb ik het maar op gegeven.

</details>

<details>
<summary>Darkmode </summary>

### Dark, grey en lightmode

Een van de eisen die ik had was darkmode en ik had aan het begin nog wat moeite om het werkend te krijgen. 

Ik gebruikte eerst een checkbox en een :target door elkaar wat eigenlijk niet zo handig was. Dat was al mijn eerste fout want ik hoefde alleen een linkje te maken die de target aansprak. Toen ik dat eenmaal door had kreeg ik het al vrij snel onder de knie. 

Ik had een target op de body, head en html. Ik had eerst wat moeite met het aanspreken van de body maar toen ging ik weer even de aanspreek-tekens lezen van css en toen had ik het door. 

Nu heb ik een light, grey en darkmode toegepast met verschillende kleuren paletten. 

```css
/* darkmode (neon)*/
body:target {
  --white: black;
  --black: white;
  --pink: #ff0099;
  --orange: #ff6600;
  --yellow: #f3f315;
  --green: #83f52c;
  --blue: #6e0dd0;
  --thinStroke: 0.3em;
  --thicStroke: 1em;
}

/* greymode (grijs achtige kleuren)*/
head:target ~ body {
  --white: #cccccc;
  --black: #323232;
  --pink: #ee6677;
  --orange: #aa3377;
  --yellow: #ccbb44;
  --green: #228833;
  --blue: #66ccee;
  --thinStroke: 0.3em;
  --thicStroke: 1em;
}

/* lightmode (pastel)*/
html:target > body {
  --white: white;
  --black: black;
  --pink: #f886a8;
  --orange: #fe8d6f;
  --yellow: #fdc453;
  --green: #dfdd6c;
  --blue: #a0dde0;
  --thinStroke: 0.3em;
  --thicStroke: 1em;
}
```

![Schermafbeelding 2020-02-27 om 11 41 22](https://user-images.githubusercontent.com/45541885/75437277-45b87f00-5956-11ea-803b-b21fd4143015.png)

![Schermafbeelding 2020-02-27 om 11 41 45](https://user-images.githubusercontent.com/45541885/75437284-47824280-5956-11ea-9de1-d622cecab317.png)

![Schermafbeelding 2020-02-27 om 11 41 51](https://user-images.githubusercontent.com/45541885/75437292-49e49c80-5956-11ea-8a76-aee6b2f08347.png)

Je kan ook zonder de toggle werken. Dan werk je met de instellingen van iemand. Dat doe je op deze manier. Mijn probleem was eerst dat ik een root nog om de kleuren had gezet. Dit hoefde niet in de code hierboven en dus ook niet hier. 
```css
/* https://css-tricks.com/dark-modes-with-css/ */
@media (prefers-color-scheme: dark) {
  :root {
    --white: white;
    --black: black;
    --pink: #f886a8;
    --orange: #fe8d6f;
    --yellow: #fdc453;
    --green: #dfdd6c;
    --blue: #a0dde0;
    --thinStroke: 0.3em;
    --thicStroke: 1em;
  } 
}
```
Ik kan niet testen of het echt werkt. Dat moet ik nog even bij iemand anders doen (ik heb een oude versie waarin het niet werkt)

</details>