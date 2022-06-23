# Product Biografie Discover, Emile Kost

In deze wiki ga ik mijn gehele proces doorlopen en stap voor stap vertellen wat ik elke week heb gedaan. Ik heb heel erg veel geleerd bij de meesterproef en ik ben elke week dichterbij het eindresultaat gekomen.

## Week 1
In week een lag de focus vooral op het contact leggen met de opdrachtgever. Onze opdrachtgever is Thierno Balde. Wij die dinsdag ons eerste gesprek met Thierno hebben. Voor het gesprek met Thierno heb ik samen met Joep een vragenlijst opgesteld met punten die wij graag zouden willen weten. Na het beantwoorden van onze vragen hadden wij een beter beeld over wat er van ons verwacht wordt. Na ons eerste gesprek zijn we begonnen met het opstellen van een debriefing die wij aan onze begeleider Koop hebben voorgelegd. Naast het kennismaken met de opdrachtgever heb ik allereerst onderzoek gedaan naar de DISC test en hoe je deze zou moeten opzetten in eventuele code later. De eerste week was vanwege Hemelvaart een erg korte week, dus is deze week puur en alleen geweest voor het contact leggen en oriënteren met de opdrachtgever.

### De vragen voor Thierno
* Wat hebben jullie nu?
* Hoe komen jullie aan de vacatures?
* Is er een bepaalde huisstijl waar wij ons aan moeten houden?
* In hoeverre moet de backend worden uitgewerkt?
* Hoe gaan we de wekelijkse oplever momenten doen?

### Opdracht beschrijving gebaseerd op gesprek met Thierno eerste week
De aanleiding van deze opdracht is dat veel mensen na het afronden van hun opleiding niet een duidelijk beeld hebben van een baan die zij zoeken en wat zij zelf willen. De doelstelling van dit project is dat de gebruikers een beter beeld van hun persoonlijkheid krijgen. Aan de hand van de persoonlijkheidstest krijgt de gebruiker een overzichtelijke lijst van passende vacatures (disc model). Eventueel waar nodig worden vervolgstappen aangeboden zoals omscholingsopties. Ook is nog een doel dat bedrijven kunnen zoeken naar relevante kandidaten. 
Wij werken samen met de CMD Agency, zij hebben al vooronderzoek gedaan en aan de hand daar van gaan zij uiteindelijk een ontwerp aan ons presenteren. Wij gaan dan kijken in hoeverre dat haalbaar is met betrekking tot de technische functionaliteiten. Aan ons is nu de taak om te experimenteren met de technische functionaliteiten. Wij gaan prototypes maken en op basis van iteraties dit uiteindelijk toepassen op de website.
 
De eindgebruikers zijn werkzoekenden die niet goed weten wat voor baan zij zoeken, en werkgevers die op zoek zijn naar nieuwe werknemers.

## Week 2
In de eerste week werd de focus heel erg gelegd op het scrapen van vacatures van andere vacaturebanken. Dit blijkt echter best wel illegaal te zijn en het een lastige code omdat de meeste vacaturebanken qua code heel erg slecht zijn gestructureerd waardoor het lastig is om met een blok code bij verschillende vacaturebanken alle vacatures op te halen. Dit was gelukkig ook niet voor mij een focus punt. Mijn doel was om vacatures te gaan plaatsen in een database en ze vanaf daar op te halen. Toch wilde ik wel graag het scrapen uit proberen.
```
const getRawJobData = (url) => {
    return fetch(url)
    .then((response) => response.text())
    .then((data) => {
        return data
    })
}

// URL which is necessary to fetch
const url = 'https://www.werkzoeken.nl/vacatures/?what=&r=20&fid=&ga_network=g&ga_keyword=jobbird&ga_matchtype=e&ga_targetid=kwd-37698426697&ga_placement=&ga_loc_physical_ms=1010542&ga_loc_interest_ms=&utm_source=google&source=go42c77153ada88cdcdf0902c06169b3&utm_medium=cpc&utm_campaign=[a]_Concurrenten_-_locatie_targeting&campaign_source=vo&gclid=Cj0KCQjwhLKUBhDiARIsAMaTLnGw8zeJ_5Uik5fx9HdIn_Dc7xrC00JEpp47rTTxJlRu0CR7r2YHU3waAsmJEALw_wcB';

const getJobOffers = async () => {
    const jobOffersRawData = await getRawJobData(url);
    
    // console.log(jobOffersRawData);
}

getJobOffers();

const parsedData = cheerio.load(
    `
    <p id="desc_cv" class="display_none">
    Een account is nodig om je veilig toegang te geven tot de CV documenten van onze leden. Je kunt hierna gelijk door 105.126 CV's zoeken en het CV downloaden. </p>
    `
```

