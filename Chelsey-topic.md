# Error handling

## Waarom is het belangrijk?
Het juist behandelen van een error is belangrijk, omdat dit de user experience enorm verbeterd. Wanneer er een fout optreed en de gebruiker krijgt alleen een vage foutmelding, of helemaal niks te zien, is dit niet erg nuttig. Ook is het beter voor de prestatie van de app.

<br>

## Soorten error handling:

### Error object:
Het error object is een ingebouwd Nodejs object, waaruit je handige informatie kan halen, in het geval van een error. Wanneer je de error.stack bijvoorbeeld logt, kun je zien waardoor de error komt en waar deze gecreëerd is. Ook kun je het error object zelf een error message geven. Een error object wordt gecombineerd met ‘throw’. Dit betekent dat wanneer de code gelezen wordt en Javascript het woord throw ziet, het gelijk stopt met uitvoeren. 
Meestal wordt de error/throw gebruikt samen met de try/catch. Dit komt omdat wanneer je een error throw, je deze moet opvangen. Anders kan deze de hele code stoppen.  

### Try/Catch
In de try wrapper probeer je de functie die je wilt uitvoeren, dit is waar de mogelijke error kan voorkomen. Wanneer er een error is wordt deze dus opgevangen door de catch. De catch krijgt dan de throw error, met een actie of een console log. 

### Promises:
Wanneer je werkt met promises maak je gebruik van een promise chain. Wanneer er bij een van de promises een fout optreed, wordt er gecheckt voor de dichtstbijzijnde fouten handler. Deze, .catch, kan overal in de chain staan. Deze methode lijkt erg op de try/catch methode, maar dan in een chain. 

Promises kunnen ook gebruikt worden in een async/await functie. Hierbij zet je de parameters (resolve, reject). Wanneer er een error is, reject hij met het error object. Wanneer het goed gaat resolve je met het resultaat dat daarna gebruikt kan worden. 

### If/else

If/else is een conditional statement. Je voert een functie uit wanneer wat in het If-statement staat 'true' is. Wanneer deze 'false' is, voer je de else functies uit. Hiermee kun je dus voor errors checken met een conditional statement. 

<br>

## Error handling in de app

### Standaard form validation

In de login en registreren pagina's zit standaard form validatie. Dit komt van HTML zelf. Wanneer je bij je form input de type op 'email' zet, herkent HTML dit. HTML gaat hierdoor kijken naar of in het veld een tekst met een @ er in wordt gevuld. Als dit niet zo is, krijg je een berichtje 'Gebruik een @ in het e-mailadres.'   

Wanneer je het wachtwoord veld de type 'password' geeft, wordt het wachtwoord standaard weergegeven als stipjes, of obscured text zoals HTML dat zelf noemt. Deze types aan de input geven zijn een makkelijke manier om standaard validatie toe te voegen, en de gebruiker veel tijd te besparen. 

### Extra Form Validation 

Wanneer je je voorkeuren invult kan het gebeuren dat deze geen resultaten weergeven. Dit komt doordat sommige steden+prijzen combinaties niet bestaan. Daarom is het belangrijk om wanneer dit gebeurd, feedback hiervan te geven. Dit heb ik met een combinatie van if/else statements, try/catch wrappers en alerts gedaan. 

In een try staat:

Wanneer (IF) de terugkomst van de database **niet** gelijk staat aan null, rendert hij de resultaten pagina. 
Wanneer deze wel gelijk staat aan null (ELSE), herlaad hij de form pagina, en krijg je een melding van alert-node: 'Dit huis bestaat niet'.
Alert-node is een npm package, die hetzelfde werkt als javascript alert. 

In de catch staat:
Wanneer het helemaal fout gaat wordt het opgevangen door de catch met een alert: error message. 



## Sources

https://nodejs.org/en/knowledge/errors/what-is-the-error-object/  
https://stackify.com/node-js-error-handling/   
https://javascript.info/promise-error-handling   
https://www.honeybadger.io/blog/errors-nodejs/   
https://www.npmjs.com/package/alert-node  

