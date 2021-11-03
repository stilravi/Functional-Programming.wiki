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