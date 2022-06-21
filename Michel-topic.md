# Passport & remodeling the database and backend to mongoose & using password hashing :computer:
## Passport
Voor de logica van de app wilde ik ervoor zorgen dat er gebruikers aangemaakt kunnen worden met voorkeuren om vervolgens huizen te filtreren op basis van deze voorkeuren. Om dit mogelijk te maken heb ik door middel van passport en express session een register en login systeem gecreëerd. Om er voor te zorgen dat de applicatie altijd een zelfde structuur data behoud heb ik ook de database gemodeleerd.

Door middel van een passport strategy is het mogelijk om een gebruiker te authenticeren, hiervoor wordt passport-local gebruikt. Met een lokale strategy wordt er gezocht naar een username binnen de database die waar vervolgs de ingevoerde username mee gematcht wordt, tegelijkertijd wordt ook de ingevoerde wachtwoord met de database wachtwoord vergeleken. De wachtwoorde zijn gehashed door middel van bcrypt zodat als de database uitgelekt wordt niet alle wachtwoorden zomaar te achterhalen zijn.
### Local strategy 
~~~
module.exports = (passport) => {
    passport.use(new LocalStrategy((username, password, done ) => {

        User.findOne({username: username}, (err, user) => {
            if (err) throw err;
            if (!user) {
                return done(null, false, {message: 'Username not found'});
            }

            bcrypt.compare(password, user.password, (err, isMatch) => {
                if (err) throw err;
                if (isMatch) {
                    return done(null, user)
                } else {
                    return done(null, false, {message: 'Password does not match'});
                }
            })
        })        
    }))

    passport.serializeUser((user, done) => {
        done(null, user.id);
    })

    passport.deserializeUser((id, done) => {
        User.findById(id, function(err, user){
            done(err, user)
        })
    })
}
~~~
Zodra de user gevonden is moet de user geserialized en gedeserialized worden.
### Serialize betekend dat er een sessie gemaakt wordt.
* ```express-session``` creëerd een ```req.session``` object, die ontstaat wanneer de ```app.use(session())``` wordt aangeroepen.
* ```passport``` voegt vervolgens de object ```req.session.passport``` toe aan de ```req.session```.
* Dus waar het uiteindelijk op neer komt is dat de functie ```serializeUser()``` een authenticated user object ontvangt van de strategy en deze koppelt aan de req.session.

### De deserializeUser functie
In de deserializeUser functie wordt de daadwerkelijk user uit de database opgehaald aan de hand van de user.id key vanuit de serialize user functie. ```User.findById(id, function(err, user){done(err, user)})```

Tot slot is er nog een daadwerkelijke authenticate call die er uit ziet als volgt:
~~~
const authenticateUser = async (req, res, next) => {

  passport.authenticate('local', {
    successRedirect: '/filter',
    failureRedirect: '/login'
  })(req, res, next);
};
~~~
In deze functie wordt de user daadwerkelijk geauthenticate en gestored in de session. Als de login foutief afloopt wordt de gebruiker terug geleid naar de login pagina, anders gaat diegene verder met de applicatie flow. Tot slot heeft Zaid als optimalisatie een isLoggedin en een notLoggedin functie geschreven, deze functies geeft hij mee aan de get routes om te controleren of er daadwerkelijk iemand ingelogd is. De reden hiervoor is omdat alle functionaliteiten naast de home, register en login pagina bestemd zijn voor een ingelogde gebruiker.

# Mongoose
Door middel van mongoose heb ik de database gemodeleerd, voor dat ik hier verder uitleg over geen wil ik kort mededelen dat ik ondanks er nog geen huizen worden toegevoegd via de applicatie er wel al functionaliteit voor heb geschreven. De reden hiervoor is dat mocht er uiteindelijk een route voor gemaakt worden diegenen hoeft dan alleen de housecontroller binnen te halen en de functie in de post method aan te roepen.

## Schema's en modules
Omdat MongoDB een non-relational database is ontvangt MongoDB alles wat je er naar toestuurd ongeacht hoe het gestructureerd is. MongoDB heeft documenten per collection. Door mongoose te gebruiken in combinatie met MongoDB kan er structuur en zelfs relaties gemaakt worden tussen collections zoals een relational database ook zou doen. Het relatie gedeelte ging mij niet goed af maar het maken van structuur was erg fijn voor de logica in mijn hoofd.

### User Schema
~~~
const userSchema = new Schema({
    username: {
        type: String,
        required: [true, `Vul asltublieft een username in.`]
    },
    password: {
        type: String,
        required: [true, `Vergeet niet uw gewenste wachtwoord in te voeren.`]
    },
    preferences: {
        stad: String,
        budget: Number
    },
    refreshToken: String
},{
    collection: 'users'
}, {
    toJSON: {
        virtuals: true
    }
});
~~~
### House schema
~~~
const houseSchema = new Schema({
    prijs: {
        type: Number,
        required: [true, `Vul asltublieft de prijs in.`]
    },
    naam: {
        type: String,
        required: [true, `Vul asltublieft het adres in.`]
    },
    stad: {
        type: String,
        required: [true, `Vul asltublieft de stadsnaam in.`]
    },
    favorited: {
        type: Boolean,
        default: false
    },
    foto: {
        type: String,
        default: true
    }
},{
    collection: 'houses'
}, {
    toJSON: {
        virtuals: true
    }
});
~~~
Na het uitdenken en schrijven van de ```Schema's``` moeten deze geëxporteerd worden. Afhankelijk van hoeveel schema's er zijn moet er met een ```,```  de schemas gescheiden worden bijvoorbeeld: ```module.exports = { User, House }```. Na het exporteren van de schema's moeten deze daar waar zij gebruikt gaan worden gerequired worden met brackets ```const { User } = require("../models/schemas");```, het nut van deze brackets zijn dat je de functies zonder dot notatie los kan aanroepen. Tot slot kan je door User aan te roepen door de database navigeren bijvoorbeeld:
### controleren of er al een user in de database bestaat
~~~
const duplicate = await User.findOne({username: username}).exec();
    if (duplicate) return res.status(409); //Conflict
~~~
### en vervolgens daadwerkelijk de user creëren
~~~
await User.create ({
    'username': username,
    'password': hasedPwd,
    preferences: {
        stad: null,
        budget: null
    }
});
~~~

### Sources
* [Stackoverflow explanation serialize and deserialize](https://stackoverflow.com/questions/27637609/understanding-passport-serialize-deserialize)
* [Passport documentation](https://www.passportjs.org/docs/)
* [Youtube tutorial](https://www.youtube.com/watch?v=mAOxWf36YLo&t=545s)
* [Stackoverflow explanation curly braces in require](https://stackoverflow.com/questions/38660022/curly-brackets-braces-in-node-js-require-statement)
* [Mongoose schema's](https://mongoosejs.com/docs/guide.html#definition)
* [Mongoose models](https://mongoosejs.com/docs/guide.html#models)




