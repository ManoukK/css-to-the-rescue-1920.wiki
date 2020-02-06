# Concept

#### Achtergrond met svg elementen

```html 
<svg width="300px" height="300px">
	<pattern id="pattern-circles" x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse">
		<circle cx="20" cy="20" r="15"  />
	</pattern>
	<rect x="0" y="0" width="300px" height="300px" fill="url(#pattern-circles)" />
</svg>
```

#### Elementen selecteren 

```css
:nth-of-type(1n)
```