## Fetch functie van de Enquete Dataset
### Fetch uitproberen
Na wat onderzoek gedaan te hebben naar Fetch en wat filmpjes te kijken ben ik zelf gaan proberen om de Dataset te koppelen met Fetch. Daarvoor heb ik het volgende stukje code geschreven:

```javascript
fetch("./dataset/dataset.json")
  .then(response => response.json())
  .then(data => {
    data.forEach(object => {
        let result = removeQuestionMarks(object['Kaas is ook een zoogdier?']);
        console.log(result);
    })
  });
```

Hierbij geef ik aan dat de Dataset te vinden is op deze locatie: ```./dataset/dataset.json```. Vervolgens geef ik met ```.then``` de volgende stap uit. Fetch werkt namelijk Asynchroon wat betekend dat de volgende stap pas uitgevoerd wordt als de stap daarvoor klaar is. Met de ```.then``` geef ik de volgende stap aan daar geef ik aan met ```response.json()``` dat het om JSON data gaat.

Daarna geef ik met de ```.then``` die daarna weer komt aan dat er een forEach loop moet gaan gebeuren waarin vervolgens ook weer iets moet gebeuren. Ik wil namelijk dat van elk object de resultaten van één vraag getoond worden in de console. Dit doe ik doormiddel van een ```let``` aan te maken genaamd result. ```let result = removeQuestionMarks(object['Kaas is ook een zoogdier?']);```. Hierbij geef ik ook aan dat er een functie genaamd removeQuestionMarks moet gaan uit voeren waarbij alleen de antwoorden op de vraag ```['Kaas is ook een zoogdier?']``` worden meegenomen. De resultaten hiervan log ik vervolgens in de console.

### Functions toevoegen

Vervolgens ben ik wat Functions gaan schrijven die de Dataset gaan opschonen. Deze zijn te vinden op de [Functions](Functions) pagina. Deze functies moeten natuurlijk uitgevoerd worden om te kunnen werken. Dit is waarom ik deze ga aanroepen in de forEach loop omdat ik wil dat die functies per antwoord uitgevoerd moeten worden. Dit is de volgende code geworden:
```javascript
fetch("./dataset/dataset.json") // Fetch het bestand genaam dataset.json
.then(response => response.json())
.then(data => {
  data.forEach(object => { // Voor elk object uit de Dataset moet het volgende gebeuren:
      let result = changeToString(object['Kaas is ook een zoogdier?']);
      result = removeQuestionMarks(result)
      result = removeDots(result)
      result = removeCapitals(result)
      console.log(result);
      printResults(result);
  });
});
```

Zo als hierboven te zien is geef ik het resultaat (result) telkens door aan een volgende functie die dan wordt uitgevoerd. Dit doe ik doormiddel van de parameter ```(result)``` mee te geven. Vervolgens wordt er iets uitgevoerd in de functie en die stuurt het resultaat weer terug. De functies waar het precies om gaat zijn op de [Functions](Functions) pagina te vinden.

Aan het eind log in het opgeschoonde resultaat nog eens in de console. Daarna geef ik aan dat de functie ```printResults(result);``` uitgevoerd kan worden waar het opgeschoonde resultaat dus aan mee gestuurd wordt door de parameter.
