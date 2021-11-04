Om Functional Programming te snappen heb ik kort onderzoek gedaan naar wat Functional Programming nou precies is en wat hoe je het kan toepassen. Ik leg het hieronder uit hoe Functional Programming ongeveer werkt en welke Filmpjes / Artikelen ik gebruikt heb om dit iets beter te snappen.

Bij Functional Programming zijn de functies eigenlijk "king". Alles wordt dus opgedeeld in kleinere functies waar vanuit alles gebeurd. Hierbij ligt de focus ook op het schrijven van zogeheten "Pure Functions". Hieronder een voorbeeld hiervan:

<br/>

```javascript
Function Pure(a,b)
{
    return a+b;
}
```

```javascript
int z;
function notPure(){
    z = z+10;
}
```

[Bron van dit voorbeeld](https://www.guru99.com/functional-programming-tutorial.html)

<br/>

Bij de eerste functie is de functie zogenaamd "pure" geschreven. Dit betekend dat de functie iets terug stuurt naar de plek waar hij wordt opgeroepen en dat dit ook hetzelfde is als wat de functie binnenkrijgt via de parameter. Bij de tweede functie is dit niet het geval en wordt het ook wel ""impure" of "not pure" genoemd

Functional Programming is veel meer dan dit alleen maar ik laat dit voorbeeld even zien om een klein onderdeel hiervan te laten zien.