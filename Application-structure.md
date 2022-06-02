## Server Flow

De gebruiker komt op een index pagina waarbij je een lijst van games ziet. Die kunnen zij liken en dat wordt gestuurd naar de server. 

## Client data naar de server

Wanneer de gebruiker een game like, dan word er een boolean op de server client naar "true" geüpdate. Daarnaast worden de Games_id naar de user collection verstuurd in een array. Met een filter functie worden dan de games opgehaald die true zijn en dat word weer weergeven op mygames pagina. 

Je kan als gebruiker ook je games unliken en dan word ook een boolean verstuurd en de game_id worden dan ook verwijderd.

## Routes

Ik heb 2 routes index waar alle games instaan en mygamnes pagina waar je heen kan navigeren waar alle games staan die je hebt gelikt.

```
// index
app.get("/", async (req, res) => {
  try {
    const games = await db.collection("game_collection").find({}, {}).toArray();
    const user = await db.collection("user").find({}, {}).toArray();

    res.render("pages/index", { games, user });
  } catch (error) {
    console.log(error);
  }
});
```