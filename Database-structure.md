## Database


## Datamodel

Mijn database bestaat uit 2 collection van game_collection en user. In de game_collection staan alle games opgeslagen en bij user alleen de user en game_id. 

![Datamodel](https://github.com/Nowyme/BlockTechgenius/blob/main/static/img/datamodel.png)

## Database Structuur

 In MongoDB ziet het zo eruit:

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