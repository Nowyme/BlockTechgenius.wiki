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
### Accessibility Reduce motion
Voor sommige mensen zijn bewegingen in een applicatie heel erg storend of ervaren bewegingsziekte. Voor deze mensen heb ik een reduce motion   JS geïmplementeerd. Dit zorgt ervoor dat alle animatie worden gestopt of beperkt. 
```
const mediaQuery = window.matchMedia("(prefers-reduced-motion: reduce)");

if (!mediaQuery || mediaQuery.matches) {
  slideAnimation.style.animation = "none";
}else{
  slideAnimation.style.animation = "slide 60s ease infinite";
}
```
### Intersection Observer
Dit laat alleen covers zien wanneer het inbeeld is. Dit geeft een mooie animatie en leuke gebruikerservaring. Wanneer Javascript niet werkt dan zal alle covers te voor schijn komen. 
```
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

## Code & Support
Voor dit applicatie heb ik de volgende ES6 features:
* **const** voor declareren van variable
* **Arrow** voor functies

### CSS
Voor CSS heb ik gewerkt met accessibility feature en ook keyframes om animatie te maken. Ik heb daarnaast ook gebruikt gemaakt van custom properties voor de verschillende kleuren. Mijn applicatie is zelf al in darkmode maar als ik een lightmode wilt toevoegen kan dat snel gemaakt worden omdat alles in custom properties is.  

### Browsers
Ik heb mijn applicatie getest op verschillende browsers en het werkt allemaal. Voor accessibility feature en Javascript moet je bij sommige browsers wel refreshen. 
* Chrome
* Edge
* Brave
* Safari
* Firefox