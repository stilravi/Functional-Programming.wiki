## Eerste versie van de Fetch functie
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

Daarna geef ik met de ```.then``` die daarna weer komt aan dat er een forEach loop moet gaan gebeuren waarin vervolgens ook weer iets moet gebeuren. Ik wil namelijk dat van elk object de resultaten van één vraag getoond worden in de console. Dit doe ik doormiddel van een ```let``` aan te maken genaamd result. ```let result = removeQuestionMarks(object['Kaas is ook een zoogdier?']);```. Hierbij geef ik ook aan dat er een functie genaamd removeQuestionMarks moet gaan uit voeren waarbij alleen de antwoorden op de vraag ```['Kaas is ook een zoogdier?']``` worden meegenomen.