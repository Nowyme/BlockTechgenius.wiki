## Progressive enhancement
PE is ontwerp principe waarbij de basis content en functionaliteiten voor zoveel mensen toegankelijk is. Dit is een stukje functionaliteit dat 
altijd werkt op alle moderne en oudere browsers. Wanneer een applicatie niet volledig werkt, dan moet de functionaliteit alsnog werken maar dan met beperkingen om zo de beste mogelijk gebruikservaring te bieden.

### Voorbeelden
* **Google search**
 wanneer je Javascript uit hebt dan werken de autocomplete niet maar je kan nog wel handmatig zelf intypen.
* **Fonts** wanneer je browser niet een fancy font kan laden dan wordt er standaard font gebruikt die op je browser al op zit.

## Mijn idee

WEB API
Ik heb voor mijn applicatie 2 PE kunnen bedenken. Allereerst gebruik ik een web API intersection observer en dat houd in dat alle covers worden pas geladen wanneer het in beeld is. Als javascript niet werkt dan laat hij alle covers van de game zien. Dit is voor de gebruiker handig om toch de basis functie van de applicatie te kunnen gebruiken. 

Public API
Voor public API heb ik ervoor zorgt dat er een default img komt te staan wanneer het ophalen van covers niet lukt met Javascript.