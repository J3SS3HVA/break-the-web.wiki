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

