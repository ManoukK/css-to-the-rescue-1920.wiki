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
# Properties
