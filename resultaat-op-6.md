Mijn laatste test is dat ik Javascript heb uit gezet om te kijken wat er allemaal anders is


## Wat is mij opgevallen

### Site is niet responsive

Het eerste wat mij opviel is dat de site niet meer veranderd wanneer ik de window kleiner maak.

Het is dus zo dat ergens in de javascript code zit die die de content size laat aanpassen wanneer het beeld formaat anders is.

Daarnaast keek ik naar de css styling en kwam niks van een media query tegen.

**oplossing**

gebruik geen javascript om de site responisve te maken maar, met css media query's 

<img width="300px" src="https://github.com/J3SS3HVA/break-the-web/assets/144009667/007df935-aa9b-4ce8-b727-a5f13d0c9538">

<hr>

### iframe is er niet meer

1 van de elementen die verdwijnt is een iframe met daarin een link van hun locatie op google maps.

Google maps in een iframe op een website word ook gezien als een 3rd party widgt van google die op javascript draait en werkt alleen als javascript ook aanstaat.


**(mogelijke) oplossingen**

Een paar oplossingen hiervoor is om in plaats van de iframe met google maps erin alleen een link ervan te maken die je naar google maps leid.

Je kan ook met progressive enhancment enkele basis features erin doen waarbij geen javascript nodig voor is.

Als laats kan je er ook voor kiezen om een andere kaartdienst te gebruiken die misschien amper gebruik maakt van javascript.
![Schermafbeelding 2024-04-16 134220](https://github.com/J3SS3HVA/break-the-web/assets/144009667/85060804-ddf2-4a7f-86ac-ba4fabd1ce7c)

<hr>

### carousel

Het laatste wat ik ben tegen gekomen is dat er een verschil is bij de carrousel is wanneer javascript uit en aanstaat

Met javascript krijg je de mogelijkheid om naar de vorige en volgende slide van de carrousel te gaan wanneer je erover hovert
![Schermafbeelding 2024-04-16 165746](https://github.com/J3SS3HVA/break-the-web/assets/144009667/70198fc6-ab85-4a2f-a9e2-86e42ee691af)

Zonder Javascript heeft ie dat niet. toch gaat hij wel om de tijd uit zichzelf naar rechts
![Schermafbeelding 2024-04-16 165709](https://github.com/J3SS3HVA/break-the-web/assets/144009667/c2ab8e1f-4d98-4cfc-a94f-b15a6f83fe88)

**oplossingen**

Een mogelijke oplossing voor dit is om de carousel volledig van html en css te maken door radio buttons te gebruiken

hier is hoe je dat kan doen in css
```css
.carousel [type="radio"]:checked ~ .carousel-items {
  transform: translateX(-100%);
}
```

Dit is opzich niet iets noodzakelijks ,omdat zonder javascript de carousel nog steeds uit zichzelf naar rechts beweegt

