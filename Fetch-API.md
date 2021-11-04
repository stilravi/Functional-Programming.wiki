Deze keer is het de bedoeling dat we de data uit een bestaande Rest API naar keuze halen. Ik heb gekozen voor de Punk API. Ook heb ik gekozen om dit weer op een Fetch manier te doen. Als eerste heb ik het op de volgende manier gedaan:

<br/>

```javascript
function fetchData() {
    fetch('https://api.punkapi.com/v2/beers')
        .then(response => response.json())
        .then(data => {
            showResults(data)
        })
        .catch((err) => {
            console.log(err)
        })
}
```

<br/>

Dit is eigenlijk een beetje op dezelfde manier gedaan hoe ik het eerst ook gedaan heb met de Enquete Dataset. Ik heb alleen natuurlijk nu een Endpoint van een API ingevuld ```https://api.punkapi.com/v2/beers```. Ook heb ik een ```.catch(err)``` toegevoegd om de Error op te vangen en te loggen in de Console als deze er is.
```javascript
.catch((err) => {
            console.log(err)
        })
```