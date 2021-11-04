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

Ik maak een ```const``` aan genaamd ```html``` waarin ik vervolgens de .map functie gebruik van JavaScript. Dit ziet er als volgt uit:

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
```



difference between function expression and declaration