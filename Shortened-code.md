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



