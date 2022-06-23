# Product Biografie Discover, Emile Kost

In deze wiki ga ik mijn gehele proces doorlopen en stap voor stap vertellen wat ik elke week heb gedaan. Ik heb heel erg veel geleerd bij de meesterproef en ik ben elke week dichterbij het eindresultaat gekomen.

## Week 0 en 1
In deze andere halve week lag de focus vooral op het contact leggen met de opdrachtgever. Onze opdrachtgever is Thierno Balde. Wij hadden dinsdag ons eerste gesprek met Thierno. Voor het gesprek met Thierno heb ik samen met Joep een vragenlijst opgesteld met punten die wij graag zouden willen weten. Na het beantwoorden van onze vragen hadden wij een beter beeld over wat er van ons verwacht wordt. Na ons eerste gesprek zijn we begonnen met het opstellen van een debriefing die wij aan onze begeleider Koop hebben voorgelegd. Naast het kennismaken met de opdrachtgever heb ik allereerst onderzoek gedaan naar de DISC test en hoe je deze zou moeten opzetten in eventuele code later. De eerste week was vanwege Hemelvaart een erg korte week, dus is deze week puur en alleen geweest voor het contact leggen en oriënteren met de opdrachtgever.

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

### Wat ging goed?
* Het contact met de opdrachtgever ging vrij soepel
* Duidelijke debriefing

### Wat ging minder goed?
* Ik wist niet dat we zouden samenwerken met CMD Agency

## Week 2
In de eerste week werd de focus heel erg gelegd op het scrapen van vacatures van andere vacaturebanken. Dit blijkt echter best wel illegaal te zijn en het een lastige code omdat de meeste vacaturebanken qua code heel erg slecht zijn gestructureerd waardoor het lastig is om met een blok code bij verschillende vacaturebanken alle vacatures op te halen. Dit was gelukkig ook niet voor mij een focus punt. Mijn doel was om vacatures te gaan plaatsen in een database en ze vanaf daar op te halen. Toch wilde ik wel graag het scrapen uit proberen.

### Scrapen van data
```
 const path = require('path');
 const fs = require('fs');
 const bodyParser = require('body-parser');

import cheerio from 'cheerio';
import fetch from 'node-fetch';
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
app.post('/', (req, res) => {
    let username = JSON.stringify(req.body)
    fs.writeFile('usernames.json', username, 'utf8', cb => {
        console.log(username);
    })
    res.render('index')
})
```
Om html te kunnen scrapen van een website heb je verschillende packages nodig. De eerste is Cheerio, die het scrapen daadwerkelijk mogelijk maakt. Daarnaast had ik ook nog express body parser en node-fetch nodig om de waarde van de html op te halen en om de functie fetch() te gebruiken om zo de url van de website te kunnen ophalen. Hierdoor kon ik daadwerkelijk de data ophalen van de website.
De functies werken als volgt: Eerst moet je een variabele maken van de url van de website waarvan je de tekst content wilt hebben. Daarna kan je door middel van node-fetch de functie fetch gebruiken om zo de url op te halen. Als dit gedaan is maak je van de response een tekst door middel van .text. Daarna kan je door middel van cheerio.load precies aangeven welk element je wilt renderen op jouw eigen pagina. Het is hierbij wel belangrijk dat elementen een class hebben.

Al snel werd mij duidelijk dat dit niet de juiste manier zal zijn voor ons eindproduct. Scrapen is namelijk vaak illegaal. Daarnaast zijn de meeste vacaturebanken zeer slecht gestructureerd met onduidelijke classes en variërende structuren. Als de opdrachtgever daadwerkelijk een vacaturebank wil uitwerken zullen zij zelf vacatures moeten leveren. Het is mijn bedoeling om deze vacatures zelf te linken aan een database om ze hiervandaan te gaan ophalen. Dit is de juiste manier om overzichtelijk en legaal vacature data te plaatsen op de website.

### Registreer en login functie
In week twee ben ik ook nog aan de slag gegaan met het login systeem van onze website. Het is namelijk belangrijk dat data zoals de uitslag van de DISC persoonlijkheidstest gekoppeld kan worden aan een bepaald persoon. Na het kijken van meerdere tutorials en mij inlezen over het onderwerp ben ik uiteindelijk tot een oplossing gekomen. In deze week wordt de persoonsdata nog niet opgeslagen in een database maar wordt het in een lege array gezet.
#### App.js bestand
```
const bcrypt = require('bcrypt');
const passport = require('passport');

const initializePassport = require('./passport-config.js');
initializePassport(
  passport,
  email => users.find(user => user.email === email),
  id => users.find(user => user.id === id)
);

app.post('/register', checkNotAuthenticated, async (req, res) => {
  try {
    const hashedPassword = await bcrypt.hash(req.body.password, 10)
    const users = []

    users.push({
      id: Date.now().toString(),
      name: req.body.name,
      email: req.body.email,
      password: hashedPassword
    })

app.post('/login', checkNotAuthenticated, passport.authenticate('local', {
  successRedirect: '/',
  failureRedirect: '/login',
  failureFlash: true
}))
```
Voor het inlog systeem had ik verschillende packages nodig. De eerste is Passport. Passport is een middelware die het met ejs heel gemakkelijk maakt om een registreer en login systeem te bouwen. Door Passport kan er een account worden aangemaakt en kan het de input vergelijken om zo de juiste gebruiker met het juiste wachtwoord te valideren. De initializePassport functie roept het passport-config bestand aan die de waardes met elkaar vergelijkt. InitializePassport plaats de waarden bij de juiste variabele.

#### Passport-config.js bestand
````

const LocalStrategy = require('passport-local').Strategy;
const bcrypt = require('bcrypt');

function initialize(passport, getUserByEmail, getUserById) {
    const authenticateUser = async (email, password, done) => {
        const user = getUserByEmail(email)
        if(user == null) {
            return done(null, false, { message: 'Er is geen account met dit emailadres'});
        }

        try {
            if(await bcrypt.compare(password, user.password)) {
                return done(null, user)
            } else {
                return done(null, false, { message: 'Het wachtwoord is incorrect' })
            }
        } catch(error) {
            return done(error)
        }
    }

    passport.use(new LocalStrategy({usernameField: 'email'}, authenticateUser))
    passport.serializeUser((user, done) => done(null, user.id))
    passport.deserializeUser((id, done) => {
        return done(null, getUserById(id))
    })
}

module.exports = initialize
````
In het passport-config bestand wordt de input van het inlog formulier vergeleken met de verschillende gebruikersnamen en wachtwoorden. Passport zorgt ervoor deze data met elkaar wordt vergeleken en geeft waar nodig de juiste fout melding. Als Passport de juiste gebruikersnaam en het juiste wachtwoord constateert, dan wordt de gebruiker doorverwezen naar de indexpagina.

````
app.post('/login', checkNotAuthenticated, passport.authenticate('local', {
  successRedirect: '/',
  failureRedirect: '/login',
  failureFlash: true
}))
````
Door middel van succesRedirect wordt de gebruiker bij het invullen van de juiste informatie doorgeleid naar de index pagina.

Ik heb in week heel erg veel geleerd. Het viel mij op dat scrapen eigenlijk helemaal geen handige manier is om vacatures op te slaan. Dit ga ik volgende week overleggen met Thieno om zelf vacatures in een database te zetten. Het meest interessante dat ik deze week heb geleerd is het ontwikkelen van een registreer en inlog systeem. Het ontwikkelen hiervan heeft eigenlijk voor weinig problemen gezorgd omdat er al heel veel te vinden is over het ontwikkelen hiervan. Tevens is het vrijwel voor iedereen dezelfde code, wat het voor mij makkelijk maakte om het op te slaan. Het enige wat verschilt is wat je na het registreren met de data wilt doen. In mijn geval wordt dit het plaatsen van de data in een database, zodat er daadwerkelijk bestaande accounts zijn en zullen blijven bestaan.

## Week 3
In week drie heb ik mij de eerste dag verdiept in de database service Mongodb en Mongoose. Ik heb hier verschillende artikelen en Youtube video's over bekeken om een algemeen beeld te krijgen over hoe dit zou werken. Voordat ik deze week hiermee aan de slag zou gaan wilde ik dit eerst voorleggen aan Thierno. Thierno begreep dat scrapen lastig zou worden en vond het een goed idee om te beginnen met het ontwikkelen van een database om hier de data in op te slaan. Na de goedkeuring van Thierno was mijn eerste doel om de gebruikers informatie op te slaan in Mongodb.

### Account maken voor Mongodb
Voordat ik kon beginnen met Mongodb moest ik eerst een account aanmaken, in de hoop dat Mongodb een goede gratis service zou leveren. Gelukkig levert Mongodb een (in mijn ogen) redelijk uitgebreide gratis versie van hun database service's. Het is in 


