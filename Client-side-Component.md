## Client side Javascript
### Game Covers ophalen
Ik haal hier de top games uit de API en daaruit heb ik alleen de naam en cover gepakt end at in een array gezet. Hierin heb ik de cover url aangepast om de width en height te invullen. En dit heb ik weer in de HTML geinsert.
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

### Fallback slideshow
Wanneer Javascript niet werkt, dan verschijnt er een default img waardoor je als gebruiker niets van merkt dat er iets mis gaat.  
```
const imgAlt = document.querySelectorAll(".slide-hidden");
const slideAnimation = document.querySelector(".slide-wrapper");

imgAlt.forEach((slide) => {
  slide.remove();
});
```