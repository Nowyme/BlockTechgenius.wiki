## Database

Voor dit project heb ik MongoDB gebruikt. Dat is een gratis database waarmee je gegevens kan opslaan van de user. Het is vrij simpel in gebruik en je hoeft geen SQL te weten om MongoDB te gebruiken. 

## Datamodel

Mijn database bestaat uit 2 collection van game_collection en user. In de game_collection staan alle games opgeslagen en bij user alleen de user en game_id. 

![Datamodel](https://github.com/Nowyme/BlockTechgenius/blob/main/static/img/datamodel1.png)

## Database Structuur

 De data structuur en datatype zie je hieronder. Ik heb zo gebruikt van een array voor de movie_id in de user collection en een array voor de genre zodat ik later ook nog kan filteren op genres.

1. Collection van game_collection
```
{
  "_id":"ObjectID"
  "name": "string",
  "genre": array,
  "platform": "string",
  "img": "string",
  "like": boolean
}
```

![mongo1](https://github.com/Nowyme/BlockTechgenius/blob/main/static/img/mongo1.png)


2. Collection van user

```
{
  "_id":"ObjectID"
  "name": "string",
  "game_id": array,
 
}
```

![mongo2](https://github.com/Nowyme/BlockTechgenius/blob/main/static/img/mongo2.png)