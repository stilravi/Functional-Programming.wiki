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