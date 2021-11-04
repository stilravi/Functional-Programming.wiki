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

<br/>

```javascript
.catch((err) => {
    console.log(err)
})
```

<br/>

Nadat wij een Demo hebben gekregen van Joost Faber op welke manieren je een API kan binnenhalen ben ik wel Fetch blijven gebruiken maar heb ik het wel iets complexer en dynamischer gemaakt. Zo ben ik de code gaan opdelen in Modules zodat het niet allemaal in één bestand komt de staan. Dit heb ik dus ook met de Fetch van de API gedaan. Ik ben eerst een JS bestand aangemaakt genaamd ```fetch.js```. Daarin heb ik vervolgens de volgende Fetch code gezet:

<br/>

```javascript
import api from './api.js'
import showResults from './render.js'

function fetchData() {
    fetch(`${api.apiUrl}/${api.apiTopic}`)
        .then(response => response.json())
        .then(data => {
            showResults(data)
        })
        .catch((err) => {
            console.log(err)
        })
}

export default fetchData
```

<br/>

Ik ga niet de gehele functie uitleggen omdat ik dit al op de [Fetch pagina](https://github.com/stilravi/Functional-Programming/wiki/Dataset-Fetch) van de Dataset gedaan heb maar ik duik wel even wat dieper in hoe in het Endpoint van de API inlaad met ```fetch(`${api.apiUrl}/${api.apiTopic}`)```.

Ik heb namelijk in een apart bestandje genaamd ```api.js``` alle benodigdheden gezet van de Endpoint van de API. Dit ziet er als volgt uit: 

<br/>

```javascript
const api = {
    apiUrl: 'https://api.punkapi.com/v2',
    apiTopic: 'beers'
}

export default api
```
<br/>

Hier maken in een ```const``` aan genaamd ```api``` waarin ik de ```apiUrl``` zet en het ```apiTopic```. Vervolgens exporteer ik de const zodat ik deze in de fetch.js kan importeren. Dit exporteren doe ik met:

<br/>

```javascript
export default api
```

<br/>

Vervolgens importeer ik de api.js in de fetch.js met de volgende code:

<br/>

```javascript
import api from './api.js'
```
<br/>

In de ```fetch.js``` vul ik dus de waarden in die ik bij de ```apiUrl``` en ```apiTopic``` heb aangegeven. Dit doe ik op de volgende manier:

<br/>

```javascript
fetch(`${api.apiUrl}/${api.apiTopic}`)
```
<br/>

Uiteindelijk wordt deze Url dus ingevuld bij de Fetch: 

<br/>

```
https://api.punkapi.com/v2/beers
```

<br/>

Als laatste exporteer ik deze Fetch functie zodat deze uiteindelijk uitgevoerd kan worden in de ```index.js``` pagina.

<br/>

```javascript
export default fetchData
```
