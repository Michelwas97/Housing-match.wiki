# Optimalisering van backend en frontend code

Aller eerst wilde ik voor onze applicatie de logica zo goed mogelijk krijgen. Eerst werden huizen gefilterd op basis van een aangemaakte nep user waar de de stad en budget waarde in zat. De huizen werden gefilterd door de stad waarde van de user gelijk te krijgen met de waarde van een huis en of de req.budget gelijk of hoger dan de prijs waarde was van een huis.
## Oude voorbeeld
~~~
{
  /*** Filter route POST **/
app.post('/resultaten', async (req, res) => {

  /** Maak variabelen  **/
  const stad = req.body.stad || req.body.textfield1
  const budgetString = req.body.budget
  const budget = Number(budgetString)

  /** Stuur userdata naar db  **/
  await db.collection('user').insertOne({ stad, budget }, {})

  /** Haal huizen op uit db**/
  const dbHouses = await db
    .collection('houses')
    .findOne(
      { $and: [{ stad }, { prijs: { $lte: budget } }] },
      { projection: { _id: 0, naam: 1, prijs: 1, stad: 1 } }
    )
  let houses = JSON.stringify(dbHouses)
  houses = houses.replace(/[{}]|[""]/g, '')
  houses = houses.replace(/[':']/g, ': ')
  houses = houses.replace(/[',']/g, ', ')

  try {
    if (dbHouses == null) {
      alert('Dit huis bestaat niet, probeer andere voorkeuren')
      alertHouses

      /** render pagina **/
      res.render('pages/filter', {
        stad: req.body.stad || req.body.textfield1,
        budget: req.body.budget,
        houses
      })
    }
    else {
      /** Haal huizen op uit db**/
      const dbHouses = await db
        .collection('houses')
        .findOne(
          { $and: [{ stad }, { prijs: { $lte: budget } }] },
          { projection: { _id: 0, naam: 1, prijs: 1, stad: 1 } }
        )
      let houses = JSON.stringify(dbHouses)
      houses = houses.replace(/[{}]|[""]/g, '')
      houses = houses.replace(/[':']/g, ': ')
      houses = houses.replace(/[',']/g, ', ')

      /** render pagina **/
      res.render('pages/results', {
        stad: req.body.stad || req.body.textfield1,
        budget: req.body.budget,
        houses
      })
    }
  }
  catch {
    console.log('Voer de goede waarden in')
  }
})
}
~~~
## Nieuw geoptimaliseerde voorbeeld
Door deze optimalizatie is het mij gelukt om 16 regels overbodige code weg te werken.
~~~
/*** Filter route POST **/
const searchHouses = async (req, res) => {
 
    /** Maak variabelen  **/
    const stad = req.body.stad || req.body.textfield1
    const budgetString = req.body.budget
    const budget = Number(budgetString)
    const user = req.user;

    /** Stuur voorkeuren naar ingelogde user  **/
    await User.updateOne({username: user.username},{
      $set: { preferences: {
        stad: stad,
        budget: budget
      }} 
    }).exec();

    const currentUser = await User.findOne({username: user.username},{}).exec();
    const updatedStad = currentUser.preferences.stad;
    const updatedbudget = currentUser.preferences.budget
   
    /** Haal huizen op uit db**/
    const houses = await House.findOne({ stad: updatedStad,  prijs: { $lte: updatedbudget }}, {})
   
    try {
      if (houses == null) {
        alert('Dit huis bestaat niet, probeer andere voorkeuren')
        alertHouses
   
        /** render pagina **/
        res.render('pages/filter')
      }
      else {
        /** render pagina **/
        res.render('pages/results', { 
          stad,
          budget,
          houses 
        })
      }
    }
    catch (err) {
      console.log(err)
    }
  }
~~~
Naast de optimalisatie binnen de functie heb ik door het herschrijven en oplossen van de logica binnen het filtreren er voor gezorgd dat er een ejs view page verwijderd kon worden. Dit zorgde er ook voor dat de applicatie in zijn geheel compacter en leesbaarder werd. Om deze optimalizatie mogelijk te maken heb ik daarvoor een register en login systeem gemaakt door middel van mongoose, passport en express session.

## Minify code
Tot slot om de performance van ons al bijna perfecte applicatie nog beter te maken heb ik het op me genomen om de javascript die gerund wordt te minifien. Aangezien onze bestanden al aardig goed gecompressed zijn is de performance van onze applicatie al best hoog. Alsnog wilde ik voor mijn persoonlijke ontwikkeling als developer graag leren hoe ik voor in de toekomst applicaties kan optimaliseren.

### Wat is code minificatie
Minificatie van code betekend het opruimen van overbodige whitespace, enters tabjes en extra code lines. Dit wordt gedaan om de bandwidth gebruik te verlagen. Hier is het de kunst om de functionaliteiten van de code goed te behouden en alsnog overbodig ruimte op te ruimen. De minificatie kan plaatsen vinden binnen alle core programmerings technologiën zoals HTML, CSS en Javascript.
### Voorbeeld van niet geminificeerde code
~~~
function findLocation() {
  function o(o) {
    (latitude = o.coords.latitude), (longitude = o.coords.longitude);
    const t = `https://wft-geo-db.p.rapidapi.com/v1/geo/locations/${latitude}+${longitude}/nearbyCities?radius=100&minPopulation=30000`,
      e = {
        method: "GET",
        headers: {
          "X-RapidAPI-Host": "wft-geo-db.p.rapidapi.com",
          "X-RapidAPI-Key":
            "873fdd2e2fmsh81540b4d55e8862p18db48jsnd50b25f4c0ca",
        },
      };
    fetch(t, e)
      .then((o) => {
        if (o.ok) return o.json();
        throw "failed to fetch data";
      })
      .then((o) => {
        o.data.forEach((o) => {
          function t() {
            const t = document.createElement("option");
            (t.innerHTML = String(o.city)),
              (t.value = String(o.city)),
              document.getElementById("huizen1").appendChild(t);
          }
          t();
        });
      })
      .catch((o) => console.error("Error:", o))
      .finally(() => {
        loader && loader.classList.add("loading-animation");
      });
  }
  function t() {
    console.log("Unable to retrieve your location");
  }
  navigator.geolocation
    ? navigator.geolocation.getCurrentPosition(o, t)
    : console.log("Geolocation is not supported by your browser");
}
const loader = document.querySelector("div.loader");
findLocation();
~~~
### Voorbeeld dezelfde code maar dan geminificeerd
~~~
function findLocation(){function o(o){latitude=o.coords.latitude,longitude=o.coords.longitude;const t=`https://wft-geo-db.p.rapidapi.com/v1/geo/locations/${latitude}+${longitude}/nearbyCities?radius=100&minPopulation=30000`,e={method:"GET",headers:{"X-RapidAPI-Host":"wft-geo-db.p.rapidapi.com","X-RapidAPI-Key":"873fdd2e2fmsh81540b4d55e8862p18db48jsnd50b25f4c0ca"}};fetch(t,e).then(o=>{if(o.ok)return o.json();throw"failed to fetch data"}).then(o=>{o.data.forEach(o=>{function t(){const t=document.createElement("option");t.innerHTML=String(o.city),t.value=String(o.city),document.getElementById("huizen1").appendChild(t)}t()})}).catch(o=>console.error("Error:",o)).finally(()=>{loader&&loader.classList.add("loading-animation")})}function t(){console.log("Unable to retrieve your location")}navigator.geolocation?navigator.geolocation.getCurrentPosition(o,t):console.log("Geolocation is not supported by your browser")}const loader=document.querySelector("div.loader");findLocation();
~~~
Zoals hier boven duidelijk is kan de browser hier snel doorheen omdat alles op 1 regel staan en tegen elkaar aan. Voor een developer is dit echt niet leesbaar. Gelukkig kan een developer als hij bij deze code moet door middel van linters de code mooi formatten. Hier is het dan wel weer van belang dat de developer de code opnieuw minified met behulp van een tool.

Ik persoonlijk heb een extensie van VS-Code gebruikt ```minify```.

### De voordelen van het minificeren van code
* Lagere bandwidth verbruik
* Script uitvoering wordt versneld
* Verhoging van de pagina laad snelheid
* Theft protection omdat de minified code moeilijker te lezen is (al vind ik persoonlijk dit een kleine voordeel i.v.m formatters)
* Lagere HTTP requests naar de server

### Source
[What is minification](https://kinsta.com/blog/minify-javascript/#what-is-code-minification)

