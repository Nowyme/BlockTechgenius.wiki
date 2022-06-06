## Wat zijn API's
Een API(Application Programming Interface) is een applicatie die mogelijk maakt om met 2 verschillende applicatie met elkaar te communiceren. Je kan met een API request doen om bijvoorbeeld weerdata op te halen vanuit een weerinstituut. Dit is makkelijk voor de developers omdat het dynamisch is en je hoeft weinig te onderhouden.


## Handige API's 
### Web API
Ik heb op [Developer Mozilla](https://developer.mozilla.org/en-US/docs/Web/API) verschillende web api kunnen onderzoeken en daaruit heb ik de volgende uitgekozen:

* Fetch API
* Intersection Observer API 

Ik heb als eerste Fetch gebruikt en dat is een API om request te doen om data op te halen van een API. Daarnaast gebruik ik een Intersection Observer API om de covers te laten weergeven wanneer het element in beeld is. Dit geeft een mooie animatie en het helpt de gebruiker om niet teveel informatie tegelijkertijd weer te geven.

### Public API
Ik heb op [Github](https://github.com/public-apis/public-apis) naar public API's gekeken voor games maar ik kon niet echt een game API vinden die alleen covers weergeven. Ik heb ook op [RapidAPI](https://rapidapi.com/hub) geprobeerd te zoeken naar die specifiek API waar ik op zoek bent maar daar ook heel beperkt en niet wat ik zocht. Uiteindelijk ben ik verder opzoek gegaan en ik kwam op een [IGDB API](https://www.igdb.com/api). Dit is een Twitch API dat alles van een games info ophaalt. 

Ik heb voor IGDB gekozen omdat dat de enige API was die ik de covers kon ophalen. Veel van dit soort API's zijn alleen voor een bepaalde game en niet van een database van verschillende games. Daarnaast was de documentatie best uitgebreid en je had veel opties. 

## Hoe werkt web API 
Voor web API heb ik onder andere Intersection Observer gebruikt en dat maakt een viewport aan waar je elementen kan observeren. Wanneer elementen inbeeld of niet is dan kan je leuke animatie toevoegen zoals transform: translateX. Hieronder zie je hoe ik dat heb gebruikt: 

_Intersection Observer_
```
// Intersection observer
const cards = document.querySelectorAll(".card-item");

const options = {
  root: null,
  threshold: 0.4,
  rootMargin: "0px",
};

const observer = new IntersectionObserver(function (entries, observer) {
  entries.forEach((entry) => {
    entry.target.classList.toggle("slide-top", entry.isIntersecting);
  });
}, options);
```
![webAPIg](https://user-images.githubusercontent.com/90156768/172170592-17b74a83-4773-4423-968d-45d62ccb875f.gif)

Voor Fetch heb ik vooral gebruikt gemaakt om data van de API op te halen. Ik haal hier alle top 10 games covers en dat wordt opgeslagen en uitgeprint.

_Fetch_
```
fetch("https://api.twitch.tv/helix/games/top", option)
  .then((response) => response.json())
  .then((data) => {
    const list = data.data;

    list.map((item) => {
      const name = item.name;
      const cover = item.box_art_url
        .replace("{width}", "500")
        .replace("{height}", "600");

      const carousel = `<li class="slide"><img src="${cover}" alt="${name}" class="slide-img"></div>`;

      document.querySelector("ul").innerHTML += carousel;
    });
  })
  .catch((err) => console.error(err));
```
![slideshowg](https://user-images.githubusercontent.com/90156768/172189793-920a9a07-8f46-4f5d-a227-86cb09078800.gif)

## OAuth 2.0
Voor de public API moest ik wel een API calls doen om de tokens te krijgen. Dit vond ik wel lastig om te doen omdat ik nog niet eerder met een API hebt gewerkt. Ik heb hiervoor `Insomnia` geïnstalleerd en dat werkt ongeveer hetzelfde als `Postman`. Ik moest een account aanmaken bij Twitch en daarna mijn applicatie registreren om Client-id en Secret keys te krijgen. Dit heb ik weer nodig om een POST te sturen naar de API. 

Met Insomnia heb ik dan een POST naar de API gestuurd met mijn Client-id en Secret keys om zo tokens te krijgen om de API te gebruiken.

![insomnia](https://github.com/Nowyme/BlockTechgenius/blob/main/static/img/insomnia.png)


