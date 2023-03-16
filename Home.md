# Server-side-rendering
## Inhoud:
* [🔍 Analyseren](https://github.com/WesleySchorel/server-side-rendering/wiki#-analyseren)
* [🎨 Ontwerpen](https://github.com/WesleySchorel/server-side-rendering/wiki#-ontwerpen)
* [🔧 Bouwen](https://github.com/WesleySchorel/server-side-rendering/wiki#-bouwen)
* [🚀 Integreren](https://github.com/WesleySchorel/server-side-rendering/wiki#-integreren)
* [✅ Testen](https://github.com/WesleySchorel/server-side-rendering/wiki#-testen)
* [☑️ Definitions of done](https://github.com/WesleySchorel/server-side-rendering/wiki#%EF%B8%8F-definitions-of-done)

## 🔍 Analyseren
### Briefing
Op 6 maart kwam mijn opdrachtgever langs bij ons. De opdrachtgever heeft ons uitgelegd wat de bedoeling was van de opdracht. 

Tijdens de briefing hebben we per user story screenshots van relevant studentenwerk uit semester 1 verzameld om een beeld te krijgen van wat er miste in de API en hoe wat de opdrachtgever voor ogen had bij dit project. Hier kan je het mirobord vinden: [https://miro.com/app/board/uXjVPhXSEn0=/](https://miro.com/app/board/uXjVPhXSEn0=/)

Ook hebben we tijdens ons gesprek overlegd welke gegevens al in de Rest Api stonden of welke gegevens eventueel nog moesten worden toegevoegd aan de Rest Api.

### Userstories
De opdrachtgever heeft ons twee userstories gegeven, De userstories die ik tijdens sprint 8 zal behandelen zijn:

> 1. Als gebruiker wil ik een overzicht van toegankelijkheidsrichtlijnen kunnen bekijken, om te begrijpen wat er moet gebeuren om een website/app toegankelijker te maken.

> 2. Als gebruiker wil ik detail informatie over een toegankelijkheidsrichtlijn bekijken, om te beoordelen of mijn website/app voldoet aan de richtlijn.

### Debriefing
Samen met de medestudenten en de opdrachtgever Vervoerregio Amsterdam hebben we afgesproken om één gezamelijke debriefing te versturen. We hebben in een groepje na besproken en gecontroleerd of iedereen begreep wat de bedoeling was. Sascha heeft de mail met de debriefing opgesteld en deze hebben we met zijn alle nagelezen en gecontroleerd. We hebben enkele kleine aanpassingen gemaakt en de debriefing verstuurd naar onze opdrachtgever.

![image](https://user-images.githubusercontent.com/112857487/225592394-790184fa-d990-4782-bfda-36b980af73ce.png)

### Best Practices
We hebben de opdracht gekregen om Best Practices op te stellen. Ik heb voor elke fase uit de Development Lifecycle een Best Practice opgesteld: [https://github.com/WesleySchorel/server-side-rendering/wiki/Best-practices](https://github.com/WesleySchorel/server-side-rendering/wiki/Best-practices)

### Tweede overleg API
We hebben op 13 maart met de leden van Vervoerregio Amsterdam een nieuw overleg gehad over de data die in de Rest Api staat. We hebben nogmaals gekeken naar welke data we nodig hebben en welke data er nog toegevoegd zou moeten worden. We hebben nu een beetje met de data kunnen werken en hierdoor hadden we nieuwe ideeen en inzichten.

Op 14 maar heeft Krijn de API verbeterd en allemaal dingen toegevoegd aan de API.

## 🎨 Ontwerpen
De huidige website zal ik gaan bouwen in het oude ontwerp om eerst alle data op de juiste manier in te laden. Maar ik ben begonnen met het verbeteren van dit design.

## 🔧 Bouwen
In de bouwfase heb ik gebruik gemaakt van verschillende server-side en client-side methoden en technieken en ik heb deze ingezet om mijn ontwerp te kunnen realiseren. Je vind hier onder een paar voorbeelden uit mijn code.

In de vorige sprint heb ik geleerd hoe ik gegevens uit een Rest API kan ophalen en hoe ik deze data kan gebruiken op mijn website. Voor dit project heb ik mijn gegevens opgehaald uit de Rest API van https://api.vervoerregio-amsterdam.fdnd.nl//.

De server van mijn website werkte niet meer na 14 maart. Ik ben toen naar Sasha gegaan om samen met hem te kijken wat het probleem was. 
```js
const url = 'https://api.vervoerregio-amsterdam.fdnd.nl/api/v1/principles'
```

Doordat principles in de API hernoemd was naar principes lukte het niet om de  API op te halen. Ik heb dit dus veranderd en toen werkte mijn website weer.
```js
const url = 'https://api.vervoerregio-amsterdam.fdnd.nl/api/v1/principes'
```

Op de website heb ik routing toegepast. Dit maakt een route voor de index:
```js
app.get('/toolboard', function (req, res) {
  console.log(data)
  res.render('toolboard', {api: data, active: '/toolboard'})
})
```

Ik heb in de code van de website ook gebruik gemaakt van loops. Hierdoor wordt de structuur in deze code herhaalt. Hier is een voorbeeld van een forEach loop die in mijn code zit.
```js
<% api.principes.forEach(principe=> {
        %>
        <%= principe.titel %>
          <%})%>
```

Ik heb gebruik gemaakt van Accordions om op deze manier een uitklapbare knop te maken. Hieronder ze je hoe ik dat gedaan heb.
```js
 let acc = document.getElementsByClassName("accordion");
 let i;
 
 for (i = 0; i < acc.length; i++) {
   acc[i].addEventListener("click", function() {
     this.classList.toggle("active");
     let panel = this.nextElementSibling;
     if (panel.style.maxHeight) {
       panel.style.maxHeight = null;
     } else {
       panel.style.maxHeight = panel.scrollHeight + "px";
     } 
   });
 }
```

## 🚀 Integreren
Open de terminal in Visual Studio Code en installeer Node doormiddel van het commando npm init. Voer hierna npm install uit. Om de pagina te open start je een server op door middel van npm start. Als de server weer gesloten moet worden kan je control + c / ^c gebruiken.

In de intergratie fase heb ik de Toolgankelijk Tool (de website) voor Vervoerregio Amsterdam naar Github gepusht. Via cyclic.sh heb ik deze repo geselecteerd om zo mijn website via cyclic.sh online te zetten.

De link die cyclic genereerde was: [https://doubtful-sweatpants-dog.cyclic.app/](https://doubtful-sweatpants-dog.cyclic.app/)

## ✅ Testen

## ☑️ Definitions of done
[✔️] Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API

[✔️] Je website is online gepubliceerd

[✔️] Je hebt je proces bijgehouden in de Wiki

[✔️] Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren

[] Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen

[✔️] Je toont aan dat je in de bouwfase verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren
