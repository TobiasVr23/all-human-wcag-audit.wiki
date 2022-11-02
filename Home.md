## Ik heb de website marktplaats gekozen, en deze site heeft een accessibility rating van 81.
***
![Schermopname (25)](https://user-images.githubusercontent.com/112855854/197475884-cec88407-34b0-4b85-ab7f-5028695c9258.png)
***
### Lighthouse test
De verbeterpunten zijn:
* Een div heeft aria-hidden true waardoor het niet terug gevonden kan worden door assistive technologie.
* In de code zou dit simpelweg verwijderd kunnen worden om het op te lossen.
* Buttons en links hebben geen naam waardoor het moeilijker is om te weten waar ze voor zijn.
* Dit is ook makkelijk op te lossen door een titel te geven. 
* Ook is de contrast tussen de kleuren die Marktplaats gebruikt (wit en licht-oranje) niet heel sterk.

### Keyboard test:
Ik heb door alle elementen kunnen scrollen door de tab knop te gebruiken. Niet-interactieve content kon ook niet geselecteerd worden met tab dus dat is ook een pluspunt.

### Screenreader test:
Met de screenreader ging het ook prima, alle afbeeldingen hebben labels. Het logo en de zoekbutton helaas niet. De screenreader ging de website op logische volgorde af. Er waren wel een paar elementen wat voor de screenreader onzichtbaar was en daardoor was de accessibility score wat lager. Ik heb hiervoor het programma NVDA gebruikt.

### Interactieve elementen test:
Voor de interactieve elementen was het bij de meeste buttons duidelijk dat het een link was maar dat ontbrak nog wel op sommige plekken. Ook had elk interactief element een hover functie ie liet zien wanneer de muis er op staat.

### Headings en landmarks test:
Bij de headings and landmarks was er niet veel gebruik gemaakt van headings waardoor de belangrijke delen niet makkelijk ertussen uit te filteren waren. Ook werd er geen goed gebruik gemaakt van nav en header elementen waardoor gebruikers niet snel tussen deze elementen konden springen.

Over het algemeen vind ik het een redelijk goede website voor accessibility, maar er zijn zeker nog verbeterpunten.