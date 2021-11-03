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

Hierbij geef ik aan dat de Dataset te vinden is op deze locatie: ```./dataset/dataset.json```