## Server Flow

De gebruiker komt op een index pagina waarbij je een lijst van games ziet. Die kunnen zij liken en dat wordt gestuurd naar de server. In navbar kan je op "Mijngames" klikken, je navigeert naar "Mygames" en daar zie je alle geliked games. Je kan ook naar "Add game" navigeren waarmee je een game kan toevoegen aan de library.   

## Client data naar de server

**Liking**\
Wanneer de gebruiker een game like, dan wordt de games_id naar de user collection verstuurd die in een array is opgeslagen. Met een filter functie worden dan de game_id vergeleken met de database van games. Wanneer die gelijk is zijn wordt die weergegeven op de "mygames" pagina.
Je kan als gebruiker ook je games unliken en dan wordt de game_id verwijderd van de user database.

**Add game**\
Wanneer de gebruiker een forum invult met naam, platform en een foto dan worden alle data naar de server verstuurd die dan weer naar de database post. Hierdoor zie je in de game library de nieuwe game die je net hebt toegevoegd. 

## Routes

Ik heb 3 routes gemaakt. Zo heb ik een index pagina waar alle games library staan. Hier zie je alle games die je kan liken. Wanneer je like, dan zie je dat in de "mygames" page en dat is een aparte route. Daarnaast heb ik nog een form page waar je games kan toevoegen aan de game library en dit is ook een route.

**Index page waar alle games in staan**
```
// index
app.get('/', async (req, res) => {
  const games = await db.collection('game_collection').find({}, {}).toArray();
  const user = await db.collection('user').findOne({
    _id: ObjectId('62967307a4ff59e9678d2943'),
  });

  const gamesMatch = games.filter(
    (game) => !user.game_id.includes(String(game._id))
  );

  res.render('pages/index', { gamesMatch });
});
```
**Mygames page waar alle geliked games in staan**
```
// mygames display
app.get('/mygames', async (req, res) => {
  const user = await db.collection('user').findOne({
    _id: ObjectId('62967307a4ff59e9678d2943'),
  });
  const games = await db.collection('game_collection').find({}, {}).toArray();

  const userGames = games.filter((game) =>
    user.game_id.includes(String(game._id))
  );

  res.render('pages/mygames', { userGames });
});
```
**Add game page waar je game kan toevoegen**
```
// add game data req & sent to database
app.post('/addgame', upload.single('image'), async (req, res) => {
  console.log(req.file);

  let gameInfo = {
    name: req.body.name,
    platform: req.body.platform,
    img: req.file.filename,
  };
  await db.collection('game_collection').insertOne(gameInfo);
  res.redirect('/');
});
```