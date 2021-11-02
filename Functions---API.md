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

difference between function expression and declaration