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
Tijdens de keyboard merkte ik dat de flow van mijn index.html pagina niet goed was (zo kon ik niet komen bij veel elementen met tabben). Dit is de reden waarom ik bij de elementen die niet focusable waren maar wel focusable moesten zijn `tabindex = 0` toegevoegd, de pagina heeft dankzij tabindex een veel betere flow. Ik kan nu gemakkelijk bij alle elementen binnen index.html.

Verder heeft de pagina een witte of zwarte outline, zo kan je makkelijk volgen waar je bent tijdens het tabben.

_Hieronder een foto van de pagina:_

<img src="https://user-images.githubusercontent.com/112855878/199832360-dc9e7bf8-5474-41c7-b043-afff7a502fc3.png" width="25%">


### Screenreader en interactive elements test
### Headings en landmarks test

## Conclusie
Ik heb naar de problemen gekeken van de Lighthouse audit, keyboard test, screenreader/interactive elements test en headings/landmarks test en de problemen hiervan opgelost. 