## Mongodb en Mongoose
Om data op te slaan hebben wij voor het eerst met een database gewerkt. Hiervoor hebben wij de cloud based database Atlas van Mongodb gebruikt. Dit hebben wij gecombineerd met Mongoose, zodat er makkelijk gecommuniceerd kan worden tussen de server en de database. In dit kopje gaan we bespreken hoe we hier tot gekomen zijn.

### Account en database maken op Mongodb
Na het maken van een account kan je gelijk een gratis database aanmaken. Deze hoef je alleen een titel te geven en voila. In deze database kan je verschillende collecties aanmaken. Deze collecties kan je in een Javascript bestand meegeven hoe je ze gestructureerd wilt hebben en welke data er moet worden opgeslagen. Het is een good practice als de naam van de collectie een meervoud is van de Schema's die er later in komen te staan.
<img width="1219" alt="Schermafbeelding 2022-06-23 om 19 39 42" src="https://user-images.githubusercontent.com/70690100/175360965-5a66e866-375b-48b5-909d-a933fba41e02.png">

### Connectie krijgen met de database
Om een connectie met de database op te zetten kan je op de website een url aanvragen. In deze url moet je alleen nog je developer gebruikersnaam
en wachtwoord toevoegen. 
````
mongoose.connect(dbURI, { useNewUrlParser: true, useUnifiedTopology: true })
  .then((result) => app.listen(3500), console.log('Mongodb connected'))
  .catch((error) => console.log(error + 'has occured'))
````

### Schema opstellen
Om de data te structureren hebben wij in een Javascript bestand een Schema opgezet. In dit schema's maken we titels aan en willen wij weten om wat voor data het gaat. Dit kan bijvoorbeeld een String, Array of Boolean zijn.
````
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

//This is how the structure of the data is going to look like
const blogSchema = new Schema({
    name: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true
    },
    password: {
        type: String,
        required: true
    },
    favorites: {
        type: [String],
        required: false
    },
    dominant: {
        type: Number,
        required: false
    },
    interactive: {
        type: Number,
        required: false
    },
    stable: {
        type: Number,
        required: false
    },
    conscientious: {
        type: Number,
        required: false
    }
}, { timestamps: true });

//Blog is user

const Blog = mongoose.model('Blog', blogSchema);
module.exports = Blog;
````
Dit datamodel wordt later weer geexporteerd naar het app.js bestand zodat de data daadwerkelijk erin kan worden gezet. Omdat de titel het enkelvoud is van de meervoudige collectie naam, weet Mongoose precies om welke collectie het gaat.

### Opslaan van data
Het opslaan van data wordt hieronder in de code uitleg besproken.

## Uitleg van de code
Hieronder gaan wij de gehele code uitleggen. Wij hebben Node.js gebruikt gecombineerd met EJS. Hieronder vertellen wij de technische keuzes die wij hebben gemaakt en hoe wij hierdoor tot het uiteindelijke eindproduct zijn gekomen.

### Registreren en inloggen met een account
Bij ons concept moet er veel persoonlijke data worden verwerkt. Discover is namelijk een vacaturebank die interactief met gebruikers omgaat en daarom informatie moet kunnen opslaan dat gekoppeld kan worden aan een account. Voor het data opslaan hebben wij gebruik gemaakt van Mongodb database, hierover later meer. Voor het registreer en inlog systeem hebben wij gebruikt gemaakt van Passport en Bcrypt. Passport wordt gebruikt voor het relatief gemakkelijk opstellen van een login systeem en Bcrypt wordt gebruikt voor het encrypten van het wachtwoord. De gebruiker kan pas daadwerkelijk toegang krijgen tot ons product als hij een account heeft geregistreerd en succesvol heeft ingelogd.

#### Registreren van het account
```
app.post('/register', checkNotAuthenticated, async (req, res) => {
  try {
    const hashedPassword = await bcrypt.hash(req.body.password, 10)

    //This is the required data that has to be stored in mongodb
    const blog = new Blog({
      name: req.body.name,
      email: req.body.email,
      password: hashedPassword,
    })
    
    //Saves user account data in mongodb, password is still secure and encrypted
    blog.save()
      .then((result) => {
        console.log(result)
      })
      .catch((err) => {
        console.log(error)
      })

    res.redirect('/login')
  } catch {
    res.redirect('/register')
  }
})
```
Op de registreer pagina moet de gebruiker zijn email, naam en een zelfbedacht wachtwoord invullen. Deze data wordt door middel van Body-parser uit de formulieren opgehaald. Dit is mogelijk door req.body omdat wij Body-parser hebben gebruikt.
Na het ophalen van de waardes. Wij hebben gebruikt gemaakt van een try statement zodat tijdens het uitvoeren van de code tegelijkertijd naar foutmeldingen wordt gezocht. Bij de variabele user wordt er een nieuw dataobject voor Mongodb aangemaakt. Door middel van .save wordt uiteindelijk de data in de database opgeslagen.  Deze informatie zal gekoppeld worden aan een uniek objectId en kan later opnieuw worden opgehaald.

#### Inloggen
Na het aanmaken van een account wordt de gebruiker doorverwezen naar de login pagina. Hier moet de gebruiker inloggen met zijn email en wachtwoord. Als dit succesvol wordt gedaan, dan wordt in het app.js bestand aangegeven dat de gebruiker moet worden doorverwezen naar de index pagina door middel van succesRedirect: '/'. Als dit niet zo is, dan blijft de gebruiker op de login pagina en kan hij het opnieuw proberen.
```
app.post('/login', checkNotAuthenticated, passport.authenticate('local', {
  successRedirect: '/',
  failureRedirect: '/login',
  failureFlash: true
}))
```
In de app.post van de login pagina wordt hier aangegeven wat moet gebeuren bij het succesvol of onsuccesvol invullen van het login form. 

##### Passport-config.js
Het passport-config Javascript bestand is de functionaliteit die controleert of de waarden van het inlog form hetzelfde zijn als eerder aangemaakte data vanuit de registreer pagina. De functie controleert tegelijkertijd ook of het juiste email adres bij het juiste wachtwoord is ingevuld. Waar nodig zal deze functionaliteit de juiste feedback en foutmeldingen geven.
Deze functie staat in een apart Javascript bestand om het overzicht wat meer te behouden. De functie wordt later weer geexporteerd naar het app.js bestand.
````

const LocalStrategy = require('passport-local').Strategy;
const bcrypt = require('bcrypt');
const Blog = require('./models/blog.js');

module.exports = function(passport) {
    passport.use(
        new LocalStrategy({usernameField : 'email'},(email,password,done)=> {
                //match user
                Blog.findOne({email : email})
                .then((user)=>{
                 if(!user) {
                     return done(null,false,{message : 'that email is not registered'});
                 }
                 //match pass
                 bcrypt.compare(password,user.password,(err,isMatch)=>{
                     if(err) throw err;

                     if(isMatch) {
                         return done(null,user);
                     } else {
                         return done(null,false,{message : 'pass incorrect'});
                     }
                 })
                })
                .catch((err)=> {console.log(err)})
        })
        
    )
    passport.serializeUser(function(user, done) {
        done(null, user.id);
      });
      
      passport.deserializeUser(function(id, done) {
        Blog.findById(id, function(err, user) {
          done(err, user);
        });
      }); 
}; 
````
Boven aan het bestand worden eerst de benodigde variabelen gedeclareerd. LocalStrategy zorgt ervoor dat de het email adres en het wachtwoord worden geauthenticeerd. Daarnaast is ook hier Bcrypt nodig om het wachtwoord te vergelijken. Allerlaatst wordt ook nog het Blog model gedeclareerd. Dit is het datamodel voor het account van de gebruikers. Uiteindelijk wordt de data hieruit vergeleken met de waarden van het inlog formulier. 
In de functie worden allereerst de waarden uit het inlog formulier opgehaald. Als dit voltooid is wordt deze data een op een met elkaar vergeleken door de .findOne methode die gaat zoeken naar een email die gelijk staan aan een opgeslagen email in de database. Als dit niet zo is verschijnt de melding dat er geen email geregistreerd is. Bestaat het email wel al? Dan gaat de functie verder en wordt ook het wachtwoord met elkaar vergeleken. Als dit een isMatch is (een match) dan heeft de gebruiker succesvol ingelogd. 

### Home/index pagina
Na het succesvol inloggen komt de gebruiker op de indexpagina terecht. Vanuit hier kan die gelijk de DISC test starten of kan die al browsen en zoeken naar de beschikbare vacatures. Ook kan hij hier door navigeren naar andere pagina's. Voordat de gebruiker kan beginnen met het browsen en zoeken naar vacatures moeten deze eerst worden opgehaald vanuit de database.

#### Ophalen van vacatures
````
const Offers = require('./models/joboffers.js');

app.get('/', checkAuthenticated, async (req, res, next) => {

    Offers.find((err, docs) => {
      if(!err) {
        res.render('index', {
          data: docs,
          name: req.user.name
        })
      } else {
        console.log('Failed to retrieve data')
      }
    })
})
````
Voordat er informatie vanuit de juiste collectie kan worden opgehaald moet eerst het passende datamodel worden gedeclareerd. In dit geval is dit het model jobOffers, omdat we opzoek zijn naar de vacatures. Omdat we alle vacatures willen ophalen kunnen we de methode .find() gebruiken. Hierin geven wij aan dat we errors en alle documenten zoeken. Als er geen foutmelding naar boven komt, dan wordt de indexpagina gerenderd en worden de vacatures in een object meegegeven.
En als er wel een error is dan zal dit in de console.log komen te staan, maar zolang er een connectie is met de database zal dit niet zo snel gebeuren.

#### Renderen van de vacatures
Voor het gemakkelijk renderen van data vanuit Node.js hebben wij gebruikt gemaakt van ejs. Zodat wij gemakkelijk client side Javascript in de HTML kunnen schrijven. Omdat er voor meerdere vacatures moet en worden gerenderd maken wij hier gebruik van een for loop. Dit had tevens ook met een forEach gekund. Met deze for loop gaan we door de gehele array heen en wordt een voor een elke vacature gerenderd tot dat ze allemaal zijn gerenderd.
````
  <% if(data.length) { %>
         <div class="containerVacatures">
             <ul id="vacatures">
                 <% for(let i = 0; i < data.length; i++) { %>
                 <section>
                     <li class="vacatures-li">
                         <h2> <%= data[i].title %> </h2>
                         <p> <%= data[i].introduction %> </p>
                           <ul>
                               <li> <%= data[i].location %></li>
                               <li> <%= data[i].businessSectors %></li>
                           </ul>
                           <p> <%= data[i].study %> </p>
                           <h3>Kernwoorden</h3>
                           <ul>
                               <li><%= data[i].keyword1 %></li>
                               <li><%= data[i].keyword2 %></li>
                               <li><%= data[i].keyword3 %></li>
                           </ul>
                         <button><a href="/<%= data[i].id %>"> Meer lezen...</a></button>
                     </li>
                 </section>
                 <% } %>
             </ul>
             <% } else { %>
                <p id="geen-resultaat">
                    Wij hebben helaas geen vacature gevonden met deze zoekopdracht.
                    Probeer het alsjeblieft opnieuw!
                </p>
                <% } %>
   ````
Na het opstellen van de for loop kunnen we met [i] in de HTML voor elke vacature de structuur en content bepalen.
De link in de pagina staat gelijk aan het objectId. Vanuit hier kan de gebruiker gemakkelijk door naar de detailpagina.

#### Zoeken van vacatures op de indexpagina
Op de index pagina heeft de gebruiker naast het browsen van vacatures en het starten van de DISC test ook de optie om te kunnen zoeken in de database naar vacatures. Wij hebben hier gebruik gemaakt van body parser om zo gemakkelijk waarden uit de HTML op te halen. Ook hebben wij Regex gebruikt, wat het mogelijk maakt om snel en gemakkelijk naar data te zoeken in de database.
````
app.post('/', checkAuthenticated, async (req, res) => {
  const input = req.body.search;
  console.log(input);
  let search = await Offers.find({title: {$regex: new RegExp('^' + input + '.*', 'i')}}).exec()
   .then(response => {
     console.log(response)
     res.render('index', {data: response, name: req.user.name})
   })
})
````
In de app.post van de indexpagina wordt allereerst een variabele aangemaakt die gelijk staat aan de ingevulde waarde in de zoekbalk, dit kan gemakkelijk worden opgehaald door body parser. Als dit opgehaald is dan wordt door middel van Offers.find en Regex letter voor letter gezocht naar matchende waarden. Dit wordt door Regex heel gemakkelijk gemaakt. Dit is een async functie omdat er data uit een database moet worden opgehaald. Het zoeken van deze data is een promis, waardoor er na het voltooien nog een .then gebruikt wordt om de response door te geven aan het opnieuw renderen van de indexpagina. Hier worden de vacatures vervangen door de resultaten van de zoekopdracht omdat het meegegeven object "data" wordt verandert naar deze resultaten. 
Om goede feedback aan de gebruiker te geven hebben wij in de EJS gebruik gemaakt van een if else statement. Deze checkt of de data uberhaupt bestaat. Is dit niet zo, dan krijgt de gebruiker de tekst te zien met dat er geen zoekresultaten zijn gevonden.
````
      <% } else { %>
                <p id="geen-resultaat">
                    Wij hebben helaas geen vacature gevonden met deze zoekopdracht.
                    Probeer het alsjeblieft opnieuw!
                </p>
                <% } %>
````
Dit is het else statement die na het if statement komt als er geen data is gevonden vanuit de database naar aanleiding van de zoekopdracht








