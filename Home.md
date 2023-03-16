# Server-side-rendering

## 🔍 Analyseren
### Briefing
Op 6 maart kwam mijn opdrachtgever langs bij ons. De opdrachtgever heeft ons uitgelegd wat de bedoeling was van de opdracht. 

Ook hebben we tijdens ons gesprek overlegd welke gegevens al in de Rest Api stonden of welke gegevens eventueel nog moesten worden toegevoegd aan de Rest Api.

### Userstories
De opdrachtgever heeft ons twee userstories gegeven, De userstories die ik tijdens sprint 8 zal behandelen zijn:

> 1. Als gebruiker wil ik een overzicht van toegankelijkheidsrichtlijnen kunnen bekijken, om te begrijpen wat er moet gebeuren om een website/app toegankelijker te maken.

> 2. Als gebruiker wil ik detail informatie over een toegankelijkheidsrichtlijn bekijken, om te beoordelen of mijn website/app voldoet aan de richtlijn.

### Debriefing
Samen met de medestudenten en de opdrachtgever Vervoerregio Amsterdam hebben we afgesproken om één gezamelijke debriefing te versturen. We hebben in een groepje na besproken en gecontroleerd of iedereen begreep wat de bedoeling was. Sascha heeft de mail met de debriefing opgesteld en deze hebben we met zijn alle nagelezen en gecontroleerd. We hebben enkele kleine aanpassingen gemaakt en de debriefing verstuurd naar onze opdrachtgever.

![image](https://user-images.githubusercontent.com/112857487/225592394-790184fa-d990-4782-bfda-36b980af73ce.png)

### Tweede overleg API
We hebben op 13 maart met de leden van Vervoerregio Amsterdam een nieuw overleg gehad over de data die in de Rest Api staat. We hebben nogmaals gekeken naar welke data we nodig hebben en welke data er nog toegevoegd zou moeten worden. We hebben nu een beetje met de data kunnen werken en hierdoor hadden we nieuwe ideeen en inzichten.

Op 14 maar heeft Krijn de API verbeterd en allemaal dingen toegevoegd aan de API.

## 🎨 Ontwerpen

## 🔧 Bouwen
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

## 🚀 Integreren


## ✅ Testen

## Definitions of done
[V] Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API

[V] Je website is online gepubliceerd

[V] Je hebt je proces bijgehouden in de Wiki

[V] Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren

[] Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen

[] Je toont aan dat je in de bouwfase verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren
