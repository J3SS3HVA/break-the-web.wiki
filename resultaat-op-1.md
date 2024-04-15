Ik heb een performance test gedaan bij bbhal.nl

Voordat ik de test begon heb ik alle extension's uitgezet ,want die kunnen de test results beïnvloeden.

## resultaat desktop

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

## mobile results

De results zijn veel lager bij de mobile versie 

![Schermafbeelding 2024-04-15 135112](https://github.com/J3SS3HVA/break-the-web/assets/144009667/bd359bc4-2812-4e7c-8507-5d2abcea6ba3)



### oorzaak en oplossing

Dit is de belangrijkste highlight die ik heb gevonden bij het testen van de mobiele versie

** Largest Contentful Paint element **

Largest Contentful Paint (LCP) meet de laadtijd van het grootste zichtbare element op je webpagina

De grootste content is zo groot voor mobile dat hij er 5.5s over doet om te renderen.

Mogelijke oplossing is door de afbeelding optimizen door hem een andere formaat te geven of size te verkleinen





