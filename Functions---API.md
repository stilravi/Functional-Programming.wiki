Nadat de Fetch gelukt was heb ik geprobeerd om de Data uit de PunkAPI te renderen naar het scherm. Hierbij heb ik het volgende filmpje gevolgd omdat ik dit best lastig vond en niet eerder gedaan heb:
[Fetch API & Rendering Data with JavaScript](https://www.youtube.com/watch?v=FN_ffvw_ksE&t=1138s&ab_channel=CodeBushi)

Ik heb dus eerst een functie gemaakt genaamd ```showResults(data)``` waarin ik de ```showResults(data)``` meegestuurd heb gekregen vanuit de API. Deze Functie (en de Fetch die ik al had) zijn hieronder te zien:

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

function showResults(data) {
    const html = data.map(beers => {
        return `
        <div>
            <img src="${beers.image_url}" alt="${beers.name}">
            <h3>${beers.name}</h3>
            <p>${beers.tagline}</p>
        </div>
        `
    }).join('')
    document.querySelector('#app').insertAdjacentHTML('afterbegin', html)
}

fetchData()
```

<br/>

Ik maak een ```const``` aan genaamd ```html``` waarin ik vervolgens de .map functie gebruik van JavaScript. <br/>Dit ziet er als volgt uit:

<br/>

```javascript
const html = data.map(beers => {
    return `
    <div>
        <img src="${beers.image_url}" alt="${beers.name}">
        <h3>${beers.name}</h3>
        <p>${beers.tagline}</p>
    </div>
    `
}).join('')
document.querySelector('#app').insertAdjacentHTML('afterbegin', html)
```

<br/>

In deze functie geef ik ik aan dat per object uit de API (een biertje) een ```<div>``` aangemaakt moet worden met daarin een ```<img>```,```<h3>``` en een ```<p>```. Hierin komen uiteindelijk het plaatje, de titel en de tagline per biertje te staan. Aan het eind van de .map functie heb ik ```.join('')``` staan. Dit zorgt ervoor dat uiteindelijk het resultaat in een string gezet wordt. Door de ```return``` die ik eerder benoemd heb wordt het resultaat dus uiteindelijk als string teruggestuurd.

Vervolgens geef ik aan met ```javascript document.querySelector('#app').insertAdjacentHTML('afterbegin', html)``` dat de ```html``` (de biertjes dus) worden ingeladen "na het begin (afterbegin)" van een html element met de id ```#app```. Dit doe ik met ```.insertAdjacentHTML```.

Omdat ik uiteindelijk veel in JavaScript Modules ben gaan zetten heb ik deze functie ook in een aparte module gezet genaamd ```render.js```. Deze module ziet er bijna hetzelfde uit als hierboven alleen heb importeer en exporteer ik modules en heb ik een functie toegevoegd die de een bepaald deel van de Data opschoont.

<br/>

```javascript
import removeDots from './cleaning.js' // Importeer removeDots functie van cleaning.js

function showResults(data) {
    let html = data.map(beers => { // 
        let beerTagline = removeDots(beers.tagline) // Maakt een let aan voor de beers.tagline. Voer vervolgens de functie removeDots uit.
        // Return een HTML <div> met daarin een img van het biertje, de naam van het biertje en de tagline (zonder punten).
        return `
        <li>
            <img src="${beers.image_url}" alt="${beers.name}">
            <h3>${beers.name}</h3>
            <p>${beerTagline}</p>
        </li>
        `
    }).join('') // Maakt er een string van
    // Pak het HTML element met de id #app en inset de "const html" direct na het begin van het element
    document.querySelector('#app').insertAdjacentHTML('afterbegin', html)
}

export default showResults // Exporteer de functie showResults
```

<br/>

Met deze code ```javascript let beerTagline = removeDots(beers.tagline)``` maak ik een ```let``` aan die de functie ```removeDots(beers.tagline)``` uitvoert. Deze functie die de punten weghaalt aan het eind van een de "tagline" van een biertje heb ik ook in een aparte module gezet die ik importeer in dit bestand. Deze ziet er als volgt uit:

<br/>

```javascript
function removeDots(str) {
    return str.replace(/\.+$/, ""); // Vervang alle punten (aan het eind van een string) en stuur de string (str) terug.
  // https://stackoverflow.com/questions/20925157/remove-dot-sign-from-the-end-of-the-string
}

export default removeDots // Exporteer deze functie zodat deze gebruikt kan worden in render.js
```

<br/>

Vervolgens exporteer ik deze functie weer en kan ik hem dus uitvoeren in de ```render.js```.

***NOTE:*** De Data uit de API is al bijna helemaal schoon dus heb ik alleen de punten weggehaald aan het eind van een tagline. Bij de Dataset Enquete heb ik wel meerdere opschoon functies gebruikt. Deze zijn te zien op de [Dataset Enquete Functions pagina](https://github.com/stilravi/Functional-Programming/wiki/Functions).

Omdat ik dus gebruik maak van JS Modules staat er in de ```index.js``` maar een klein stukje code die ervoor zorgt dat alle benodigdheden geïmporteerd worden. Dit ziet er als volgt uit:

<br/>

```javascript
// Import de fetch.js naar index.js
import fetchData from './modules/fetch.js'

// Voer de fetchData functie uit die uit fetch.js geimporteerd is
fetchData()
```



