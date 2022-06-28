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








