Nadat ik de Dataset gekoppeld heb met Fetch ben ik een functie gaan schrijven waarin alle vraagtekens, punten en hoofdletters van de antwoorden worden weggehaald. Ik laat hieronder ook nog even de Fetch code zien zodat er een goed totaal overzicht is te zien. De functie die ik geschreven heeft is onder de Fetch te zien.

<br/>

```javascript
fetch("./dataset/dataset.json")
  .then(response => response.json())
  .then(data => {
    data.forEach(object => {
        let result = removeQuestionMarks(object['Kaas is ook een zoogdier?']);
        console.log(result);
    })
  });

function removeQuestionMarks(data) {
  let stringify = String(data);
  return stringify.replaceAll('.', '').replaceAll('?', '').toLowerCase();;
}
```

<br/>

In de functie ```removeQuestionMarks(data)``` maak ik eerst een ```let``` genaamd ```stringify```. Vervolgens zorg ik ervoor dat met ```String(data)``` de data die is meegestuurd wordt omgezet naar een string. Dit is namelijk wat ik nodig heb. Vervolgens geef ik aan met ```return stringify.replaceAll('.', '').replaceAll('?', '').toLowerCase();;``` dat er een string terug gestuurd moet worden waarin alle punten, vraagtekens en hoofdletters weggehaald zijn.

Na wat onderzoek en gesproken te hebben met medestudenten kwam ik er achter dat dit niet helemaal de manier was omdat **Functional Programming** juist gaat over elke functie onder brengen in een aparte functie.









```javascript
fetch("./dataset/dataset.json")
.then(response => response.json())
.then(data => {
  data.forEach(object => {
      let result = changeToString(object['Kaas is ook een zoogdier?']);
      result = removeQuestionMarks(result)
      result = removeDots(result)
      result = removeCapitals(result)
      console.log(result);
  })
});

function changeToString(data) {
  let stringify = String(data);
  return stringify;
}

function removeQuestionMarks(str) {
  return str.replaceAll('?', '');
}

function removeDots(str) {
  return str.replace(/\.+$/, "");
  // https://stackoverflow.com/questions/20925157/remove-dot-sign-from-the-end-of-the-string
}

function removeCapitals(str) {
  return str.toLowerCase();
}
```