# Passport & remodeling the database and backend to mongoose & using password hashing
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

### de deserializeUser functie
In de deserializeUser functie wordt de daadwerkelijk user uit de database opgehaald aan de hand van de user.id key vanuit de serialize user functie. ```User.findById(id, function(err, user){done(err, user)})```






