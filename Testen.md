# Testfase 

## Toegankelijkheids testen
Binnen de toegankelijkheids test heb ik testen gedaan zoals de lighthouse audit, keyboard test, screenreader test en headings/landmarks test op de website dat ik maak voor Buurtcampus Oost.

### Lighthouse audit
#### Score Lighthouse
De lighthouse score van mijn website was maar 79%, er kunnen genoeg veranderingen gemaakt worden voor mijn website.

<img src="https://user-images.githubusercontent.com/112855878/199502266-c5be6e12-015e-4708-a63d-9c9cb0f37b02.png" width="40%">

#### Passed audits

_Dit zijn de audits wat Lighthouse goed vond van mijn website:_

<img src="https://user-images.githubusercontent.com/112855878/199512722-cb7334f2-c9d1-4b00-add5-4e9ad75cab19.png" width="50%">

#### Problemen
Er waren 2 automatische problemen gevonden door Lighthouse:
* Geen `alt=""` bij sommige foto's
* Slechte contrast binnen de kleurenpallet

Ik heb de problemen opgelost door een `alt="plant-naam"` toe te voegen aan de foto's en een meer donkere groen te gebruiken als kleur voor een beter contrast binnen mijn website.

_Hieronder een foto van de problemen:_

<img src="https://user-images.githubusercontent.com/112855878/199513613-923af666-c5eb-4f88-a18e-33c573d85025.png" width="50%">

### Keyboard test
Tijdens de keyboard test merkte ik dat de flow van mijn index.html pagina best goed was. Ik kon bij alle interactieve elementen, zelfs bij mijn custom elementen! Voor het geval dat ik niet bij interactieve elementen kan komen kan ik altijd `tabindex = 0` gebruiken. Ik kan gemakkelijk bij alle interactieve elementen binnen index.html.

Verder heeft de pagina een witte of zwarte outline, zo kan je makkelijk volgen waar je bent tijdens het tabben.

_Hieronder een foto van de pagina:_

<img src="https://user-images.githubusercontent.com/112855878/199834668-4c798720-0efc-42d7-9281-c29d52b63aeb.png" width="25%">



### Screenreader en interactive elements test
Ik heb custom controls en elementen interactief gemaakt voor screen readers zoals buttons, ik kon mogelijk voor het menu knop een `aria-label = "menu"` toevoegen omdat het een custom interactive element is (dit was niet nodig, screenreader kon "menu" voorlezen). verder kan je op een juiste manier door de pagina navigeren en met een screenreader begrijpen wat de interactieve elementen betekenen.

### Headings en landmarks test
Ik heb gebruik gemaakt van headings zoals h1, h2 en h3, dit is belangrijk voor screenreaders. Verder maak ik standaard gebruik van landmark elementen zoals: `<main>` en `<section>`. In mijn header zit bijvoorbeeld de logo en naam van de website + een default homepagina link, ik kan mogelijk verder de `<header>` element een `aria-role = "banner"` geven  (het was in dit geval niet nodig omdat de header element duidelijk genoeg was met de content dat er in zit). In de main zit alle content van mijn pagina, zoals informatie over de website, pijlers en de knoppen ruilen/doneren. Ik denk dat deze landmark elementen de belangrijkste zijn binnen mijn homepagina om goed te kunnen navigeren.

## A11Y checklist
Ik heb het volgende gedaan (al gedaan) volgens de A11Y checklist:

* juiste benaming van interactive elementen
* W3C check
* Titel toegevoegd voor homepagina
* landmark elementen gebruikt
* outline for keyboard tabs
* gebruik van `alt=""`
* gebruik van headings
* juiste flow van headings
* gebruik `<a>` voor links
* gebruik `<button>` voor knoppen
* gebruik van goede contrasts (in mijn geval AAA voor de contrast optie)

## Conclusie
Ik heb naar de problemen gekeken van de Lighthouse audit, keyboard test, screenreader/interactive elements test en headings/landmarks test en de problemen hiervan opgelost. Verder heb ik gekeken naar de A11Y checklist om mijn website te verbeteren, dit was een duidelijke checklist die mij veel heeft geholpen.