# Selectoren 

### ::-webkit-scrollbar
Hiermee selecteer je de gehele scrollbar van de pagina (of een andere scrollbar. Als je de scrollbar van jouw pagina wilt aanspreken kan je het zo in je css zetten 
```css
::-webkit-scrollbar {

}
```

### ::-webkit-scrollbar-track
Hiermee spreek je de lange balk van de scrollbar aan. Je kan hier van alles op stylen. Bijvoorbeeld de box-shadow, border-radius maar je kan er ook een achtergrond foto in zetten. 
```css
::-webkit-scrollbar-track {

}
```

### ::-webkit-scrollbar-thumb
Zo selecteer je het kleine schijfje van de scrollbar die aangeeft waar jij je op de pagina bevind. Ook hier kan je veel styling op toepassen. 
```css
::-webkit-scrollbar-thumb {

}
```

### :hover op scrollbar
Je kan ook :hover toepassen op de scrollbar. Zo kan je de scrollbar laten veranderen met interactie. Ik dacht dat het misschien niet zou werken omdat je het eigenlijk nergens tegenkomt maar de scrollbar reageert er wel op!

### :nth-of-type(1n)
Met deze selector kan je een van de vele p's (bijvoorbeeld) in een article aanspreken. Met (1n) geef je aan dat je het eerste element wilt. Maar je kan met deze selector hele berekeningen maken. Je kan ook zeggen dat je met (odd) alleen de oneven elementen wilt aanspreken. In de titel maak ik gebruik van (1n). N moet je zien als 0 dus wat er eigenlijk staat is (1x0)+1 = 1ste element. 

Hier zie je de selector zonder N

```css
section:nth-of-type(1) div:nth-of-type(5) > article {

}
```

### :root
Met de root maak je bovenaan in je css een soort algemene stylesheet voor jezelf zodat je altijd dezelfde waardes gaat gebruiken. Ik wist al dat je daar kleur waardes in kon stoppen alleen ik wist niet dat je ook stroke diktes, fonts en noem maar op. Je kan echt een hele style guide hiermee maken wat heel handig is!
```css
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
```

### :not()
Met de :not() selector kan je eigenlijk aangeven wat je niet wilt hebben (of dat juist weer wel). Ik heb dit bijvoorbeeld toegepast op de hover. Wanneer er niet over een element word gehoverd word er  1 keer een animatie afgespeeld. Hierdoor krijg je ook de animatie te zien als je de pagina laad maar word deze selector ook aangesproken als iemand van een element af hoverd.
 
```css
body > h2 span:nth-of-type(1):not(:hover) {
  animation-name: yellowToBlack
}
```

### :target 
Target kan je gebruiken samen met een id en een # in de link. Als bijvoorbeeld in de link #blauw staat kan je in css iets doen met die informatie door target te gebruiken. Ik vind target nog een best lastig onderdeel en wil daar nog iets meer mee werken zodat ik het beter kan begrijpen. 

```css
[href="#blauw"]:visited, body:target {
  background-color: var(--blue);
}
```

# Properties

### X en Y (svg)
Je kan de positie van de vormen binnen een SVG aanpassen met x en y. Dit zijn letterlijk de x en y asses van de vorm binnen de SVG. De vormen beginnen altijd met een 0 waarde daar. Dan staan ze in de hoek van de SVG buiten beeld. Het duurde even voordat ik begreep dat je ze dus ook een x en y waarde mee moet geven. 
```css
body > svg > rect:nth-of-type(2) {
  y: 3em;
  x: 3em;
}
```

### CX en CY (svg)
Cirkels daar in tegen werken anders dan rect's. Dat komt omdat ze rond zijn en dus een radius hebben. Hierdoor kan je niet zomaar de positie aanpassen met x en y maar moet je gebruik maken van cy en cx. 

```css
body > svg > circle {
  cx: 35px; 
  cy: 35px;
}
```

### R (svg)
Je kan ook de radius aangeven van de cirkels in een SVG. Dat doe je met R. De afstand is van het midden van de cirkel tot de rand van de cirkel. 

```css
body > svg > circle {
  cx: 35px; 
  cy: 35px;
  r: 10px;
}
```

### transition-delay 
Dit zorgt ervoor dat je een delay kan meegeven aan een transition. Standaard staat het op nul. Maar je kan het veranderen naar elke tijd in secondes. 

```css
nav label {
  transition-delay: 1.5s;
}
```
### Display: flex
Flex zorgt er voor dat je website flexibel word zonder media queries. Mijn fout was dat ik flex probeerde op de articles binnen een section. Maar je moet flex meegeven aan de parent. Dus in mijn geval moest ik flex meegeven aan de section. 

### -webkit-background-clip
Met background-clip kan je controle hebben op de achtergrond kleur of foto. Je hebt veel verschillende opties. Ik heb nu gebruik gemaakt van text. Dit zorgt ervoor dat de foto of kleur die je als achtergrond hebt gezet nu als achtergrond van de tekst word. CSS maakt er een soort mask van de tekst waar je deze waarde aan meegeeft. Als je een achtergrond foto wilt op de tekst moet je er wel voor zorgen dat color transparant is. 

```css
section article > * {
  color: transparent;
  -webkit-background-clip: text;
}
```

### -webkit-transform: rotateY en rotateX
Rotate zorgt ervoor dat je zelf kan bepalen hoe een item roteert. Je kan zoals de titel het al zegt roteren op de x of y as. Je kan ook rotateZ gebruiken. Dit roteert vanuit het midden van het element. Je kan ook gebruik maken van rotate3d. Dit werkte in mijn browser niet en ik wil hier zo nog meer informatie over vinden. 

```css
@keyframes letterspacing {
  from {letter-spacing: -3em;
    transform: rotateY(0deg);
  }
  to {letter-spacing: 1em;
    transform: rotateY(360deg);
  }
}
```

### transform: scale(2, 0.1)
Scale zorgt ervoor dat je het element kan schalen. ALs je bijvoorbeeld als waarde 2 meegeeft dan word het element 2 keer zo groot als wat het oorspronkelijk is. Je kan aan scale ook 2 waardes meegeven. De eerste waarde is de horizontale stretch en de tweede is de verticale stretch.

```css 
header:nth-of-type(3) h2 {
  transform: scale(0.1, 4);
}
```
### backdrop-filter
Backdrop filters zijn filters die je als achtergrond kan zetten zodat je bijvoorbeeld een element erachter ook nog kan zien. Het meest gebruikte is denk ik blur. Deze is nog vrij normaal met de rest. Je hebt veel verschillende filters. Stel je doet de filter op een tekst dan is de tekst zelf geen filter maar het achtergrond van de tekst dus de tekst blijft leesbaar. 

```css
section:nth-of-type(2) div:nth-of-type(1):hover > article > * {
  backdrop-filter: hue-rotate(290deg);
}
```

### cursor: url("/img/cursorSoup.png")
De cursor kan je aanpassen op activiteit of gewoon voor de hele website. Dit kan je doen door de cursor aan te spreken en in de url het gewenste plaatje mee te geven. Alleen png's en .cur werken op de cursors. Je moet altijd achter je custom cursor "auto" zetten zodat de cursor nog een fallback heeft als het plaatje niet kan laden.

```css
section:nth-of-type(1):hover{
  cursor: url("/img/cursorSoup.png"), auto;
}
```

### Keyframe animaties met from - to
Je kan animaties maken met keyframes. In de animaties kan je een from en to waarde meegeven. Zo hoef je niet na te denken over de tussenstappen die gemaakt hoeven te worden maar kan je heel simpel aangeven wat het begin punt en het eind punt moet zijn. 

```css
@keyframes pinkToWhite {
  from {fill: var(--pink);
        color: var(--pink);
  }
  to {fill: var(--white);}
}
```

### Keyframe animatie met procenten
Je kan met de animaties ook de tussenstappen wel bepalen door gebruik te maken van procenten. Je begint bij 0% en eindigt altijd bij 100%. Voor elke procent kan je wat instellen waardoor je nu wel kan bepalen wat er binnen de animatie gebeurd. 

```css
@keyframes cursorAnimation {
  0%{cursor: url("/img/cursor1.cur"), auto;}
  20%{cursor: url("/img/cursor2.cur"), auto;}
  40%{cursor: url("/img/cursor3.cur"), auto;}
  60%{cursor: url("/img/cursor4.cur"), auto;}
  80%{cursor: url("/img/cursor5.cur"), auto;}
  100%{cursor: url("/img/cursor1.cur"), auto;}
}
```

### letter-spacing
Met letter spacing kan je de ruimte tussen de letters instellen. Je kan de ruimte breder maken door positieve waardes te gebruiken maar je kan ook de ruimtes smaller maken door negatieve waardes toe te passen. 

### animation-direction: alternate;
Als je een animatie gebruikt zul je merken dat de animatie weer bij 0% begint als het af is. Dit wil je niet altijd hebben waardoor je gebruik kan maken van alternate. Dit zorgt ervoor dat de animatie weer van 100% terug gaat naar 0% waardoor (in sommige gevallen) de animatie soepel verloopt. 

```css
section:nth-of-type(3) div:nth-of-type(2):hover > article {
  animation: warpAnimation 1s infinite;
  animation-direction: alternate;
}
```

### -webkit-transform: skew(-30deg, -30deg)
Skew geeft een soort warp effect. Het is moeilijk uit te leggen en ziet er ook best gek uit. Eigenlijk worden de hoeken van het element van de ene kant naar de andere kant gedraaid. Dit kan zowel op de x as als de y as. In de titel heb ik beide gecombineerd. 

```css
@keyframes warpAnimation {
  0% {
    -webkit-transform: skew(30deg, 30deg);
  }
  100% {
    -webkit-transform: skew(-30deg, -30deg);
  }
}
```

### transform: translate(10em, -30em);
Met translate kan je het element op een andere plek zetten zonder dat de omliggende elementen daar last van hebben. Zo heb ik deze div op een andere plek gezet en verschuiven de andere div's niet ondanks dat het in een flexbox zit.

```css
section:nth-of-type(3) div:nth-of-type(4):hover > article {
  transform: translate(10em, -30em);
}
```

# Overig

### Animatie op een cursor zetten 
Je kan een animatie op een cursor zetten waardoor jouw cursor "beweegt". Je kan hier heel veel mee doen. Ik heb gekozen voor een cursor met bewegende kleuren. Deze cursor heb ik helemaal zelf gemaakt en ingevuld.

```css
html {
  animation: cursorAnimation 0.25s infinite;
}

@keyframes cursorAnimation {
  0%{cursor: url("/img/cursor1.cur"), auto;}
  20%{cursor: url("/img/cursor2.cur"), auto;}
  40%{cursor: url("/img/cursor3.cur"), auto;}
  60%{cursor: url("/img/cursor4.cur"), auto;}
  80%{cursor: url("/img/cursor5.cur"), auto;}
  100%{cursor: url("/img/cursor1.cur"), auto;}
}
```

### De kracht van * 
Ik liep een tijdje erg te stoeien om alle elementen binnen een parent aan te spreken. Ik had eerst elk element los aangesproken maar dat kan natuurlijk veel korter! Na wat googlen kwam ik er achter dat je met * alle elementen aan kan spreken binnen een parent element. Precies wat ik zocht. 

```css
section:nth-of-type(2) div:hover > article > * {
  color: var(--black);
}
```

### Meerdere transforms op een element
Ik wilde op een element meerdere transforms toepassen. Het werkte gek genoeg alleen niet. Na wat googlen kwam ik er dus achter dat je niet meerdere transform's op 1 element kan zetten zoals ik hieronder eerst deed. Als je dat wilt moet de de transform's combineren zoals ik nu heb. Nu zitten rotate en scale samen en werken ze allebei. 

```css
@keyframes rotateAndScale {
  from {
    transform: rotate(0deg) scale(1);
    /* transform: scale(1); */
  }
  to {
    transform: rotate(10deg) scale(1.5);
    /* transform: scale(1.5); */
  }
}
```

### Darkmode
Je kan in css je hele styling aanpassen op basis van darkmode. CSS kijkt dan naar jouw settings en kijkt of je darkmode aan heb staan. Zo ja, dan kan je een andere styling voor jouw website meegeven. In mijn code heb ik het even gefaked maar ik heb ook een stukje erin die wel echt kijkt naar de settings. Die ziet er zo uit: 

```css
@media (prefers-color-scheme: dark) {

}
```

Tot nu toe word het nog niet overal support.