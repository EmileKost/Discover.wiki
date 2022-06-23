# Debriefing

### Opdrachtomschrijving

De aanleiding van deze opdracht is dat veel mensen na het afronden van hun opleiding niet een duidelijk beeld hebben van een baan die zij zoeken en wat zij zelf willen. De doelstelling van dit project is dat de gebruikers een beter beeld van hun persoonlijkheid krijgen. Aan de hand van de persoonlijkheidstest krijgt de gebruiker een overzichtelijke lijst van passende vacatures (disc model). Eventueel waar nodig worden vervolgstappen aangeboden zoals omscholingsopties. Ook is nog een doel dat bedrijven kunnen zoeken naar relevante kandidaten. 
Wij werken samen met de CMD Agency, zij hebben al vooronderzoek gedaan en aan de hand daar van gaan zij uiteindelijk een ontwerp aan ons presenteren. Wij gaan dan kijken in hoeverre dat haalbaar is met betrekking tot de technische functionaliteiten. Aan ons is nu de taak om te experimenteren met de technische functionaliteiten. Wij gaan prototypes maken en op basis van iteraties dit uiteindelijk toepassen op de website. De eindgebruikers zijn werkzoekenden die niet goed weten wat voor baan zij zoeken, en werkgevers die op zoek zijn naar nieuwe werknemers.
 
### Randvoorwaarden

* Aantrekkelijke website ontwerpen
* Data ophalen van vacatures en bedrijven
* Persoonlijkheidstest
* Persoonlijke vacatures aan de hand van persoonlijkheidstest


### Samenvatting uiteindelijke werking van de website

<img width="630" alt="Schermafbeelding 2022-06-23 om 10 51 30" src="https://user-images.githubusercontent.com/74242736/175266989-1edaf0ec-3f96-4dc3-b695-a150bd7fce78.png">


# Functionaliteiten

### Profiel aanmaken

Gebruikers worden bij hun eerste bezoek van de website meteen doorverwezen naar de login pagina. Het is niet mogelijk om de website te gebruiken zonder account. Hier kan een gebruiker een profiel aanmaken voor een persoonlijke ervaring op de website. Het profiel is ook noodzakelijk om andere data van de website op te slaan, voor volgende bezoeken van de gebruiker.

### Inloggen

Als een gebruiker de website al eerder heeft bezocht kan hij inloggen met zijn account. Wanneer je niet uitlogt blijf je automatisch op je eigen account de website gebruiken bij latere bezoeken.

### Vacatures bekijken

Op de homepagina van de website kan de gebruiker uitgelichte vacatures bekijken. Hier staan een aantal vacatures onder elkaar. Ook zit er bij elke vacature een detailpagina met extra informatie, en een button om te solliciteren, en op te slaan in favorieten.

### Vacatures zoeken

Boven in de header staat een zoekfunctie waarmee de gebruiker kan zoeken naar vacatures. Dit is erg handig voor gebruikers die al weten waaar ze naar opzoek zijn.

### Vacatures toevoegen aan favorieten

Als een gebruiker een vacature wilt opslaan om later te bekijken/onthouden kan hij deze toevoegen aan favorieten. Dit wordt dan verstuurt naar de database zodat het opgeslagen staat.

### DISC persoonlijkheidstest

Voor gebruiker die nog niet zo goed weten waar ze naar opzoek zijn is de DISC test. Na het doen van deze test krijgt de gebruiker een uitslag van karaktereigenschappen. 

### Vacatures adhv DISC test (prototype)

Na het doen van de DISC test krijgt de gebruiker resultaten met overeenkomsten van verschillende DISC categorieën. Aan de hand deze resultaten krijgt hij dan relevante vacatures te zien. 


# Code bij functionaliteiten

### Profiel aanmaken

### Inloggen

### Vacatures bekijken

### Vacatures zoeken

### Vacatures toevoegen aan favorieten

### DISC persoonlijkheidstest

<img width="301" alt="Schermafbeelding 2022-06-23 om 12 24 11" src="https://user-images.githubusercontent.com/74242736/175277883-bd84d475-b318-429f-9337-65231c581b7b.png">

Ik heb elk antwoord één of meerdere classes toegewezen, voor de bijbehorende categorie van het DISC model. Vervolgens kan je dan met JS alle input radio selecteren met een class van Dominant Interactief Stabiel of Consciëntieus. Ik had online wat onderzoek gedaan naar hoe ik de persoonlijkheidstest met radio buttons kon maken. Daaruit kwam het .checked element. Hiermee kan je nalopen of een checkbox of radiobutton geselecteerd is door de gebruiker. Door een forEach te gebruiken met .checked kon ik alle radiobuttons nalopen. Vervolgens heb ik een if statement gemaakt voor wanneer de radio button gechecked is, om de counter +1 te geven aan de bijbehorende variabele. 

<img width="547" alt="Schermafbeelding 2022-06-23 om 12 24 35" src="https://user-images.githubusercontent.com/74242736/175277956-8ac07c4a-680a-423f-a19b-151f45b6fbf2.png">

<img width="661" alt="Schermafbeelding 2022-06-23 om 12 24 52" src="https://user-images.githubusercontent.com/74242736/175278018-25493183-2b29-4534-b74e-1ae1ae03cb92.png">

Als laatste worden de resultaten na het versturen van het formulier onder het kopje resultaten weergeven. Wanneer er nog geen resultaten zijn is dit niet zichtbaar, en staat er dat de gebruiker de test eerst volledig moet afmaken. 

<img width="434" alt="Schermafbeelding 2022-06-23 om 12 33 16" src="https://user-images.githubusercontent.com/74242736/175279519-be7cad5d-459f-41ce-bf9e-d2b7ff7bd277.png">
<img width="434" alt="Schermafbeelding 2022-06-23 om 12 34 22" src="https://user-images.githubusercontent.com/74242736/175279639-7f3c27b9-be1c-4712-85ca-187ce6f2a290.png">


### Vacatures adhv DISC test





# Eindproduct

Gebruikers van vacaturebanken kijken vaak even snel op een mobiel, of grondiger op een desktop of tablet. Vandaar dat het belangrijk is dat de hele website responsive is, en op elk formaat scherm goed te gebruiken. 

### Log in pagina

<img width="600" alt="Schermafbeelding 2022-06-23 om 14 45 33" src="https://user-images.githubusercontent.com/74242736/175301659-d4de8822-5f27-43d1-a1ac-1c56b865c00d.png">
<img width="200" alt="Schermafbeelding 2022-06-23 om 14 55 08" src="https://user-images.githubusercontent.com/74242736/175303531-f0865309-c9a6-4817-8d8f-7d2f205fb3c8.png">



### Register pagina

<img width="600" alt="Schermafbeelding 2022-06-23 om 14 52 33" src="https://user-images.githubusercontent.com/74242736/175302983-7f276e4c-6c3e-4eee-9bf6-a5e257a34aaf.png">
<img width="200" alt="Schermafbeelding 2022-06-23 om 14 54 52" src="https://user-images.githubusercontent.com/74242736/175303473-af476456-f604-478b-9d3f-9245e3951fbd.png">



### Home pagina

<img width="600" alt="Schermafbeelding 2022-06-23 om 14 52 45" src="https://user-images.githubusercontent.com/74242736/175303027-90bb72b9-bbb8-46db-8c2b-c8cb2d86bd30.png">
<img width="200" alt="Schermafbeelding 2022-06-23 om 14 55 29" src="https://user-images.githubusercontent.com/74242736/175303601-d3d8e7dc-9dd0-4bf1-a24e-dafd975197f9.png">


### Detail pagina vacatures

<img width="600" alt="Schermafbeelding 2022-06-23 om 15 14 21" src="https://user-images.githubusercontent.com/74242736/175307308-bbe08efa-c8db-43de-ba75-84b31d4dc1a6.png">
<img width="200" alt="Schermafbeelding 2022-06-23 om 15 14 49" src="https://user-images.githubusercontent.com/74242736/175307388-6e9780fd-a4a6-400a-8047-1e5067c10bfc.png">




### DISC test pagina

<img width="600" alt="Schermafbeelding 2022-06-23 om 14 53 16" src="https://user-images.githubusercontent.com/74242736/175303140-a333fb58-3c96-47a1-9c82-dcdef55fb06c.png">
<img width="200" alt="Schermafbeelding 2022-06-23 om 14 55 50" src="https://user-images.githubusercontent.com/74242736/175303686-ae8a9446-e4ea-4f59-a292-8cff605d25d6.png">

### Profiel pagina

<img width="600" alt="Schermafbeelding 2022-06-23 om 15 13 12" src="https://user-images.githubusercontent.com/74242736/175307054-6065414a-70f8-4c6e-9f94-e4d029cdaf26.png">
<img width="200" alt="Schermafbeelding 2022-06-23 om 15 12 18" src="https://user-images.githubusercontent.com/74242736/175306968-efe261b2-8d4a-4041-b253-5b728c77c8a1.png">