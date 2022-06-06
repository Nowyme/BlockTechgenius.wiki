## Progressive enhancement
PE is ontwerp principe waarbij de basis content en functionaliteiten voor zoveel mensen toegankelijk is. Dit is een stukje functionaliteit dat 
altijd werkt op alle moderne en oudere browsers. Wanneer een applicatie niet volledig werkt, dan moet de functionaliteit alsnog werken maar dan met beperkingen om zo de beste mogelijk gebruikservaring te bieden.

### Voorbeelden
* **Google search**
 wanneer je Javascript uit hebt dan werken de autocomplete niet maar je kan nog wel handmatig zelf intypen.

## Mijn idee

Ik heb voor mijn applicatie 2 PE kunnen bedenken. Allereerst gebruik ik een web API intersection observer en dat houd in dat alle covers worden pas geladen wanneer je pagina in beeld is. Als javascript niet werkt dan laat hij alle covers van de game zien. Dit is voor de gebruiker handig om toch de basis functie van de applicatie te kunnen gebruiken. 

Als tweede wil ik ook een img carousel gebruiken waar gebruikers kunnen swipen of klikken. Dit werkt met scroll snap maar als javascript niet werkt dan kan je altijd laten scrollen. 