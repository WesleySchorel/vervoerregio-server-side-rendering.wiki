# Server-side-rendering
## Inhoudsopgave:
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
Dingen die we besproken hebben zijn, is de gebruiker nog steeds hetzelfde en welke dingen de opdrachtgever uit de vorige sprint graag terug zou willen zien. Ik heb hier op doorgevraagd en de antwoorden serieus genomen.

### Userstories
De opdrachtgever heeft ons twee userstories gegeven, De userstories die ik tijdens sprint 8 zal behandelen zijn:

> 1. Als gebruiker wil ik een overzicht van toegankelijkheidsrichtlijnen kunnen bekijken, om te begrijpen wat er moet gebeuren om een website/app toegankelijker te maken.

> 2. Als gebruiker wil ik detail informatie over een toegankelijkheidsrichtlijn bekijken, om te beoordelen of mijn website/app voldoet aan de richtlijn.

### Debriefing
Samen met de medestudenten en de opdrachtgever Vervoerregio Amsterdam hebben we afgesproken om één gezamelijke debriefing te versturen. We hebben in een groepje na besproken en gecontroleerd of iedereen begreep wat de bedoeling was. Sascha heeft de mail met de debriefing opgesteld en deze hebben we met zijn alle nagelezen en gecontroleerd. Ik heb gevraagd en geluisterd naar de inzichten die de anderen hadden bij de debriefing. We hebben uiteindelijk enkele kleine aanpassingen gemaakt en de debriefing verstuurd naar onze opdrachtgever.

![image](https://user-images.githubusercontent.com/112857487/225592394-790184fa-d990-4782-bfda-36b980af73ce.png)

### Best Practices
We hebben de opdracht gekregen om Best Practices op te stellen. Ik heb voor elke fase uit de Development Lifecycle een Best Practice opgesteld: [https://github.com/WesleySchorel/server-side-rendering/wiki/Best-practices](https://github.com/WesleySchorel/server-side-rendering/wiki/Best-practices)

### Tweede overleg API
We hebben op 13 maart met de leden van Vervoerregio Amsterdam een nieuw overleg gehad over de data die in de Rest Api staat. We hebben nogmaals gekeken naar welke data we nodig hebben en welke data er nog toegevoegd zou moeten worden. We hebben nu een beetje met de data kunnen werken en hierdoor hadden we nieuwe ideeen en inzichten.

Op 14 maar heeft Krijn de API verbeterd en allemaal dingen toegevoegd aan de API.

### Overleg op Teams
Samen met Tom en Sasha heb ik meerdere keren overleg gehad over de API in een call in Microsoft Teams. We hebben de API uitgepluist, besproken en verbeteringen aan elkaar voorgesteld. 

![image](https://user-images.githubusercontent.com/112857487/230768189-25c72e48-9b14-45f2-ab78-af184809c5f9.png)
![image](https://user-images.githubusercontent.com/112857487/230768200-eb93d67f-b9ea-4a51-a19e-e50854c72434.png)


## 🎨 Ontwerpen
Ik heb tijdens de ontwerpfase meerdere technieken gebruikt.

Tijdens de analyse fase noemde de opdrachtgever drie websites die ze mooi vonden uit semester 1. 

https://tom-toolgankelijk.student.fdnd.nl/
https://vervoerregio-amsterdam-sascha-davidson.student.fdnd.nl/ 
https://wesley-vervoerregio.student.fdnd.nl/

In het miroboard hebben we de beste dingen uit deze websites verzameld. 
![image](https://user-images.githubusercontent.com/112857487/225609961-85e27a93-4b93-4fdb-b1a9-12537ceae07e.png)

Voor het ontwerpen heb ik verschillende schetsen gemaakt. Gebaseerd op mijn eerdere design en de andere designs die de opdrachtgever mooi vond.

![image](https://user-images.githubusercontent.com/112857487/225614102-003dd437-eec2-4f51-8598-3dcaa67e7737.png)

![image](https://user-images.githubusercontent.com/112857487/225614158-e39305d7-6971-44b8-8645-913ae6e2a67b.png)

![image](https://user-images.githubusercontent.com/112857487/225614174-7439f2d4-3f42-45d0-855c-bcc9286a9fd8.png)

Ik heb ook overlegd met de andere die betrokken zijn bij Vervoerregio Amsterdam wat hun inzichten waren op het design van het project om te vergelijken met wat ik had.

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
Ik heb de website voor de eerste keer getest via Lighthouse op toegankelijkheid. De website heeft een score van 98. Ik ga dit nog oplossen.

Ik heb de website voor een tweede keer getest weer via Lighthouse op toegankelijkheid. De home pagina heeft nu een wel een score van 100.

![image](https://user-images.githubusercontent.com/112857487/225609012-259e8ba4-e492-450e-9b48-4660d490e8e0.png)


## ☑️ Definitions of done
[✔️] Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API

[✔️] Je website is online gepubliceerd

[✔️] Je hebt je proces bijgehouden in de Wiki

[✔️] Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren

[✔️] Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen

[✔️] Je toont aan dat je in de bouwfase verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren
