> het bouwen van de userstories!

## #1 Als gebruiker... favoriete playlist 🎧
Wat heb ik nodig om dit te bouwen? De algemene soort van homepagina, en de dynamische data van voorgestelde playlist moet ik nog inladen. + ik wil nog even kijken naar de design, wat als je nog niks hebt opgeslagen? (placeholder text??)

## #4 Als gebruiker wil ik mijn instellingen kunnen opslaan 🎨
Je hebt een onderdeel waar je de instellingen kunt aangeven, wel is het makkelijk dat wanneer je dit doet het niet iedere keer opnieuw hoeft te doen. 

<img width="1508" alt="Screenshot 2024-04-04 at 11 14 21" src="https://github.com/MisahSaid/the-web-is-for-everyone-interactive-functionality/assets/144008464/90f482c5-7d4a-4972-83f1-3f4a1df1e974">

Mijn idee was dus, dat wanneer jij een thema kiest je dit dan ook meteen ziet. Zo kan je van te voren zien of dit wel is wat je wilt en leuk vind, maar ook gelijk positieve feedback krijgt dat je dus daadwerkelijk een ander thema hebt gekozen.

<img width="1508" alt="Screenshot 2024-04-04 at 11 14 45" src="https://github.com/MisahSaid/the-web-is-for-everyone-interactive-functionality/assets/144008464/c669bf98-ce10-43c6-91f4-c51d5c248f8f">

Zo zie je dan, dat wanneer je klikt op een thema, gelijk je gehele achtergrondkleur veranderd. 


### Waarom is dit goed?
Als gebruiker krijg je dan dus meteen te zien of jij de thema wel leuk vind en of het is wat je had verwacht. De eindgebruiker krijgt dus meteen al positieve feedback!

## Algemeen
Hoe kan ik mijn code zo toegankelijk mogelijk houden? Ik wil mijn website nu edvance maar niet te veel, hoe kan ik iets bereiken en bijvoorbeeld zo min mogelijk js te gebruiken? 

<img width="934" alt="Screenshot 2024-04-05 at 10 09 11" src="https://github.com/MisahSaid/the-web-is-for-everyone-interactive-functionality/assets/144008464/5ca6fada-9cf0-48da-b9eb-868864ddfdb1">

Mijn doel was dat wanneer je op een img klikt de img een outline krijgt, en uiteindelijk ook dat de gehele achtergrond verandert wanneer je een van de opties aan klikt. Maar het belangrijkste is eerst dat de gebruiker dus een positieve feedback krijgt wanneer je een optie kiest. Dit wilde ik duidelijk maken met een duidelijke outline.

En vervolgens een edvance, door de achtergrond mee te laten veranderen. DIt heb ik wel gedaan met js:

```js

let achtergrond1 = document.getElementById("1");

achtergrond1.addEventListener('click', function(){
    document.body.classList.toggle('dark');
});

let achtergrond2 = document.getElementById("2");

achtergrond2.addEventListener('click', function(){
    document.body.classList.toggle('daylight');
});

let achtergrond3 = document.getElementById("3");

achtergrond3.addEventListener('click', function(){
    document.body.classList.toggle('sunset');
});
```

 