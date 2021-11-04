Nadat ik de Dataset gekoppeld heb met Fetch ben ik een functie gaan schrijven waarin alle vraagtekens, punten en hoofdletters van de antwoorden worden weggehaald. Ik laat hieronder ook nog even de Fetch code zien zodat er een goed totaal overzicht is te zien. De functie die ik geschreven heb is onder de Fetch te zien.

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

Na wat onderzoek en gesproken te hebben met medestudenten kwam ik er achter dat dit niet helemaal de manier was omdat **Functional Programming** juist gaat over elke functie onder brengen in een aparte functie. Nadat ik hier achter kwam heb ik de functies apart onderverdeeld in kleine functies die één ding doen. Deze functies zijn hieronder te vinden:

<br />

```javascript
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

<br/>

Met deze functie ```changeToString(data)``` zet ik de data om naar een string. Vervolgens stuur ik het terug met ```return``` waarna de volgende functie kan gaan beginnen. Dit is de functie ```function removeQuestionMarks(str)```. Hiermee haal ik de vraagtekens weg en stuur ik de data ook weer terug. Hetzelfde geldt voor de functie ```removeDots(str)``` en ```removeCapitals(str)```.

Als laatste heb ik nog een functie geschreven die ervoor zorgt dat het uiteindelijke resultaat op het scherm getoond wordt. Dit is de volgende functie:

<br/>

```javascript
function printResults(str) {
  const ul = document.getElementById("list"); 
  let list = document.createElement('li'); 
  list.innerHTML = str;
  ul.appendChild(list);
}
```

Met de bovenstaande functie maar ik eerst een variabele const genaamd ```ul```. Deze pakt een element uit de HTML met het id ```list```. Vervolgens maak ik een variabele let aan die een <li> element maakt. Daarna geef ik aan dat ```str``` als HTML geplaatst moet worden in het list item. Als laatste geef ik aan met ```ul.appendChild(list);``` dat de ```list``` in de ```ul``` geplaatst moet worden.

Uiteindelijk is dit de gehele code die ik geschreven heb:

<br/>

```javascript
fetch("./dataset/dataset.json") // Fetch het bestand genaam dataset.json
.then(response => response.json())
.then(data => {
  data.forEach(object => { // Voor elk object uit de Dataset moet het volgende gebeuren:
      let result = changeToString(object['Kaas is ook een zoogdier?']); // Voer de functie changeToString uit en neem alleen de antwoorden mee van die vraag
      result = removeQuestionMarks(result) // Stuur vervolgens het resultaat door naar een andere functie
      result = removeDots(result) // Stuur vervolgens het resultaat weer door naar een andere functie
      result = removeCapitals(result) // Stuur vervolgens het resultaat door naar de andere functie
      console.log(result); // Laat het resultaat zien in de console log
      printResults(result); // Voer als laatste de functie printResults uit en stuur "result" mee als parameter
  });
});

function changeToString(data) {
  let stringify = String(data); // Maak een let aan en zet het meegestuurde om in een String 
  return stringify; // Stuur de string vervolgens weer terug
}

function removeQuestionMarks(str) {
  return str.replaceAll('?', ''); // Stuur een string terug waarin alle ? zijn vervangen door niks
}

function removeDots(str) {
  return str.replace(/\.+$/, ""); // Stuur een string terug waarin alle . aan het eind van de zin zijn vervangen door niks
  // https://stackoverflow.com/questions/20925157/remove-dot-sign-from-the-end-of-the-string
}

function removeCapitals(str) {
  return str.toLowerCase(); // Stuur een string terug waarin alles veranderd is naar kleine letters
}

function printResults(str) {
  const ul = document.getElementById("list"); // Maak een const aan genaamd ul van het element met id "list"
  let list = document.createElement('li'); // 
  list.innerHTML = str;
  ul.appendChild(list);
}
```

