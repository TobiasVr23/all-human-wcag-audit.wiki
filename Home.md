Ik heb de website marktplaats gekozen, en deze site heeft een accessibility rating van 81.
![Schermopname (25)](https://user-images.githubusercontent.com/112855854/197475884-cec88407-34b0-4b85-ab7f-5028695c9258.png)
De verbeterpunten zijn:
* Een div heeft aria-hidden true waardoor het niet terug gevonden kan worden door assistive technologie.
* In de code zou dit simpelweg verwijderd kunnen worden om het op te lossen.
* Buttons en links hebben geen naam waardoor het moeilijker is om te weten waar ze voor zijn.
* Dit is ook makkelijk op te lossen door een titel te geven. 
* Ook is de contrast tussen de kleuren die Marktplaats gebruikt (wit en licht-oranje) niet heel sterk.

Met de keyboard test waren vrijwel alle buttons en links keyboard-focusable.

Met de screenreader ging het ook prima, alle afbeeldingen hebben labels. Het logo en de zoekbutton helaas niet. Ik heb hiervoor het programma NVDA gebruikt.

Voor de interactieve elementen was het bij de meeste buttons duidelijk dat het een link was maar dat ontbrak nog wel op sommige plekken.

Bij de headings and landmarks was er niet veel gebruik gemaakt van headings waardoor de belangrijke delen niet makkelijk ertussen uit te filteren waren.