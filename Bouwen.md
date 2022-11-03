# Bouwfase

## Feedback uitwerken
Ik heb 90% van alle feedback dat ik heb gekregen tot nu toe toegepast aan mijn website. Dit zijn de punten dat ik heb veranderd:

* Kortere "generated" code bij de donated en traded pages
* Font toevoegen (van Buurtcampus Oost zelf) voor de logo
* Pijlers toevoegen op de homepagina (zien waar Buurtcampus Oost voor staat)
* Welkom text weggehaald
* Website naam veranderd van "Buurtcampus Oost" naar "Plantswap", dit is wat de opdrachtgever wilde.

Verder heb ik nog dingen veranderd zoals het menu op een betere positie plaatsen, kleurenpalet veranderen voor accessibility, AAA contrast optie toevoegen en de locatie info veranderen van form.html naar donated.html en traded.html.

_Hieronder een foto van de AAA contrast optie:_

<img src="https://user-images.githubusercontent.com/112855878/199838276-f2ea54ec-72ae-457d-a999-901cf033fdb2.png" width="20%">

Ik heb gebruik gemaakt van inline CSS, zo heb ik property waardes van classes overschreven binnen JS.

_Voorbeeld hoe ik de background color van de knoppen heb veranderd:_

``` js
let buttons = document.querySelectorAll('.ruilenDoneren')

for (let i = 0; i < buttons.length; i++) {
        // buttons
        buttons[i].style.background = "#AAC789"
        buttons[i].style.color = "#000000"
    }
```

Ik heb ook gebruik gemaakt van de classlist functie om classes toe te voegen aan bestaande classes, Ik vind dit zelf een betere oplossing. Zo maak je geen gebruik van de HTML style attribuut van elementen en heb je geen inline CSS.

_Hieronder een voorbeeld:_
``` css
/* class wordt toegevoegd aan .hoewerktHet met JS */
.hoeWerktHetContrast{ 
    border-top: #AAC789 solid 3px;
}
```

``` js
 // hoe werkt het border top
    let borderTop = document.querySelector('.hoeWerktHet')
    borderTop.classList.add("hoeWerktHetContrast") // dit is een class die toegevoegd wordt aan de class hoeWerktHet, de class bestaat al in css
```

## Contrast
Ik heb voor een beter contrast een meer donkere groen gebruikt en ook de oranje uit mijn kleurenpalet verwijderd.

_Hieronder de vergelijking:_

<img src="https://user-images.githubusercontent.com/112855878/195705423-e1ff71be-7795-4285-a70e-a31a91db417d.png" width="20%">
<img src="https://user-images.githubusercontent.com/112855878/199765812-23ba6cb3-748c-4631-a7e3-a8588ed01587.png" width="20.15%">

## Conclusie
De focus van deze bouwfase was de feedback uitwerken van sprint 2, verder gaan met je user story, werken aan een betere kleurenpalet en (voor mij) een AAA contrast optie toevoegen voor de users die dat fijn vinden. Ik ga de contrast optie toepassen op de volledige website, het is nu tijdelijk alleen op de homepagina (meer om de volledige functie te laten zien).
