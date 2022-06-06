## Progressive enhancement
PE is ontwerp principe waarbij de basis content en functionaliteiten voor zoveel mensen toegankelijk is. Dit is een stukje functionaliteit dat 
altijd werkt op alle moderne en oudere browsers. Wanneer een applicatie niet volledig werkt, dan moet de functionaliteit alsnog werken maar dan met beperkingen om zo de beste mogelijk gebruikservaring te bieden.

### Voorbeelden
* **Google search**
 wanneer je Javascript uit hebt dan werken de autocomplete niet maar je kan nog wel handmatig zelf intypen.
* **Fonts** wanneer je browser niet een fancy font kan laden dan wordt er standaard font gebruikt die op je browser al op zit.

## Mijn idee


### WEB API
Ik heb voor mijn applicatie 2 PE kunnen bedenken. Allereerst gebruik ik een web API intersection observer en dat houd in dat alle covers worden pas geladen wanneer het in beeld is. Als javascript niet werkt dan laat hij alle covers van de game zien. Dit is voor de gebruiker handig om toch de basis functie van de applicatie te kunnen gebruiken. 

**Intersection Observer**\
![webAPIg](https://user-images.githubusercontent.com/90156768/172170592-17b74a83-4773-4423-968d-45d62ccb875f.gif)

### Public API
Voor mijn slideshow haal ik alle covers uit de API. Wanneer Javascript niet werkt dan worden er standaard covers weergegeven. Dit is een fallback dat de gebruiker niets van merkt. Ik heb bewust voor dit oplossing gekozen omdat ik belangrijk vind dat de gebruiker niet het idee heeft dat zijn browser geen API kan ophalen of iets mist gaat. Ik had ook voor een error img kunnen gaan maar dat vind ik juist niet passen bij de gebruikservaring.



**API covers**\
![slideshowg](https://user-images.githubusercontent.com/90156768/172189793-920a9a07-8f46-4f5d-a227-86cb09078800.gif)

**Default covers**\
<img src="https://github.com/Nowyme/BlockTechgenius/blob/main/static/img/default.png" alt="Default" width="600"/>