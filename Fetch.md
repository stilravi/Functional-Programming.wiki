Ik heb een (klein) beetje onderzoek gedaan naar Fetch omdat ik hier nog redelijk nieuw mee ben. Ik ben eerst gaan opzoeken op internet wat Fetch precies is en wat je er mee kunt doen. Al gauw zag ik telkens (ongeveer) het zelfde voorbeeld voorbij komen met de basis structuur van een fetch functie. Dit was grotendeels zo gedaan:

<br/>

```javascript
fetch('http://example.com/movies.json')
  .then(response => response.json())
  .then(data => console.log(data));
```
<br/>

Dit is de meest simpele versie van een Fetch. Uiteindelijk kan het veel complexer en kunnen er meerdere ```.then``` toegevoegd worden. Ook kan er met een ```.catch(error)``` een Error gevangen worden als de Fetch niet goed werkt.

Naast het onderzoek wat ik zelf gedaan heb, hebben wij ook nog een gastcollege gehad van Joost Faber over de vier manieren waarop een Dataset of API gekoppeld kan worden. Dit kan op de volgende vier manieren: XML HttpRequest, Promise, Fetch en Async. Per onderdeel heeft Joost een voorbeeld laten zien hoe dit precies gedaan kan worden. Deze voorbeeld heb ik ook even hieronder gezet zodat ik voor mezelf goed een overzicht heb wat ik kan gaan gebruiken voor het koppelen van een Dataset of API.

**Note:** Uiteindelijk heb ik gekozen om de Fetch manier te gebruiken omdat ik mij hier het meest in verdiept heb en deze methode ook het beste snapte. Vandaar de keuze voor Fetch.

<br/>

## XML HttpRequest

<br/>

```javascript
import render from './helpers/render.js'
import api from './helpers/api.js'

api.topic = 'grandpa'

const target = document.querySelector('section#xhr')
const url =  `${api.endpoint}${api.topic}&api_key=${api.key}&limit=${api.limit}`
const request = new XMLHttpRequest()

target.classList.remove('hidden')

request.open('GET', url, true)
request.onload = function() {
    if (request.status >= 200 && request.status < 400) {
        // Success!
        const data = JSON.parse(request.responseText)
        render(data.data, target)
    } else {
        // We reached our target server, but it returned an error
    }
}

request.send()

export default request
``` 

<br/>

## Promise

<br/>

```javascript
import render from './helpers/render.js'
import api from './helpers/api.js'
api.topic = 'promise'

const target = document.querySelector('section#promise')
const url =  `${api.endpoint}${api.topic}&api_key=${api.key}&limit=${api.limit}`

target.classList.remove('hidden')

// Make a promise
const loadData = new Promise((resolve, reject)=> {
    const request = new XMLHttpRequest()
    request.open('GET', url, true)

    request.onload = () => {
        if (request.status >= 200 && request.status < 400) {
        // Success!
            const data = JSON.parse(request.responseText);
            resolve(data)
        } else {
        // We reached our target server, but it returned an error
            reject('no connection')
        }
    }

    request.onerror = () => {
    // There was a connection error of some sort
    }

    request.send()
})

loadData
    .then(data => render(data.data, target))
    .catch(error => console.error(error))

export default loadData
```

<br/>

## Fetch

<br/>

```javascript
import render from './helpers/render.js'
import api from './helpers/api.js'

api.topic = 'fetch'

const target = document.querySelector('section#fetch')
const url =  `${api.endpoint}${api.topic}&api_key=${api.key}&limit=${api.limit}`

target.classList.remove('hidden')

export default fetch(url).then(response => response.json())
                    .then(data => render(data.data, target))
                    .catch(err => console.error(err))
```

<br/>

## Async

<br/>

```javascript
import render from './helpers/render.js'
import api from './helpers/api.js'

api.topic = 'wait'

const target = document.querySelector('section#async')
const url =  `${api.endpoint}${api.topic}&api_key=${api.key}&limit=${api.limit}`

target.classList.remove('hidden')

const request = async () => {
    const response = await fetch(url)
    const data = await response.json()

    render(data.data, target)
}
  
export default request()
```