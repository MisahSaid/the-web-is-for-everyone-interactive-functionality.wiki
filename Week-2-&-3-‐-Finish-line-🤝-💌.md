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

## Vragenlijst!
>Punten:
> 0pt, ik ben hier nog niet aan toegekomen;
> 1pt, ik heb hiermee geëxperimenteerd, ik weet nog niet zo goed wat dit is;
> 2pt, ik begrijp dit maar kan het nog niet (helemaal) zelfstandig toepassen;
> 3pt, i got this, LIGHTWEIGHT BABY! EASY CLAP.. 

1. Ik kan uitleggen wat Node.js is en waarvoor het gebruikt wordt: 2pt

1. Ik weet wat het doel van package.json is en heb hier aanpassingen ingemaakt: 1pt

1. Ik heb met npm packages geïnstalleerd en gebruikt in het bestand server.js: 2pt

1. Ik kan met commando’s in de terminal een Node.js project stoppen en starten: 3pt

1. Ik weet waarom ik mijn Node.js project regelmatig moet herstarten en kan dit uitleggen: 2pt

1. Ik heb een strategie voor debuggen inNode.js: 1pt


1. Ik kan uitleggen wat Express.js doet en waarom het nodig is om met Node.js een website te bouwen: 2pt

1. Ik weet wat routes zijn en kan zelf een nieuwe route aanmaken: 1pt

1. Ik weet wat request en response argumenten zijn in een functie voor het laden van data: 1pt

1. Ik heb gebruik gemaakt van een request parameter om specifieke data te laden: 2pt

1. Ik kan uitleggen waarom de instelling express.urlencoded toegevoegd moet worden in het server.js file: 1pt/0pt


1. Ik kan uitleggen wat EJS doet en waarom het nodig is om met Express.js een website te maken: 1pt

1. Ik weet hoe ik data naar EJS verstuur om dit te gebruiken bij het renderen van een pagina: 1pt

1. Ik heb een nieuwe route gemaakt en nieuwe data meegegeven aan een EJS file: 2pt

1. Ik weet waar een foreach loop voor gebruikt wordt en pas het toe in een EJS file om HTML te renderen: 2pt

1. Ik kan in EJS een controle maken waarmee de avatar niet getoond wordt als deze niet in [whois.fdnd.nl](http://whois.fdnd.nl/) is ingevuld: 1pt

1. Ik heb een strategie voor debuggen in EJS: 0pt


1. Ik kan data fetchen uit een REST API: 2pt

1. Ik snap het verschil tussen HTTP_REQUESTS van het type GET, POST en PATCH: 1pt

1. Ik kan data uit een REST API filteren of sorteren: 0pt

1. Ik weet wat .then doet in de functie voor het laden van data: 1pt

1. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON: 0pt


1. Ik kan met een formulier data naar de server POST-en en gebruiken bij het renderen van een pagina: 1pt

1. Ik kan formulier data die is ge-POST opslaan in een array op de server en gebruiken bij het renderen van een pagina: 0pt

1. Ik kan formulier data die is ge-POST door middle van een PATCH HTTP_REQUEST opslaan in de REST API: 0pt

### POINTS 28
 