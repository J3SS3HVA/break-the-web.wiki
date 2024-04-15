Ik heb een performance test gedaan bij bbhal.nl

Voordat ik de test begon heb ik alle extension's uitgezet ,want die kunnen de test results beïnvloeden.

### resultaat

<img width="500px" src="https://github.com/J3SS3HVA/break-the-web/assets/144009667/1faff567-9203-4406-80b7-ff9623bfa824">

### oorzaak + oplossing

Hier zie je wat belangrijke punten die ervoor zorgen dat de website trager word.
Daarbij staat er ook een mogelijke oplossing

** Serve images in next-gen formats **

Het is een beter idee om de nieuwe image formaats te gebruiken (WebP en AVIF) om dat ze beter comprimeren.
Dat betekent dat het minder data gebruikt en ook snellere downloads kan krijgen.

** defer offscreen loading **

afbeeldingen laden soms niet in 1 keer daarom is het soms handiger om ze lager in de code te zetten en tekst wat belangrijker is wat eerder in de code te zetten zodat het belangrijkste als eerst laad

De website werkt op wordpress een goeie plugin om dit te fixen is lazy loading. Hierdoor worden media-elementen pas geladen wanneer ze in de viewport komen, wat de initiële laadtijd van de pagina kan verbeteren.

** Eliminate render-blocking resources **

De melding geeft aan dat bepaalde bronnen (resources) het eerste laden van je webpagina blokkeren. Dit betekent dat sommige JavaScript (JS) en CSS-bestanden de initiële weergave van je pagina vertragen.

mogelijke oplossingen: zorg dat de belangrijkste stylingen inline worden of zet ze bovenaan in de css tussen de { }







