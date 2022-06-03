## API's
Ik heb op Github naar public API's gekeken voor games maar ik kon niet echt een game API vinden die alleen covers weergeven. Uiteindelijk ben ik verder opzoek gegaan en ik kwam een `IGDB API` vinden. Dit is een Twitch API dat alles van ene games info ophaalt. 

Voor dit API moest ik wel een API calls doen om de tokens te krijgen. Dit vond ik wel lastig om te doen omdat ik nog niet eerder met een API hebt gewerkt. Ik heb hiervoor `Insomnia` geïnstalleerd en dat werkt ongeveer hetzelfde als `Postman`. 

Met Insomnia heb ik dan een post naar de API gestuurd met mijn license en secret keys om zo tokens te krijgen om de API te gebruiken.

## Mijn keus
Voor mijn applicatie is het belangrijk dat ik de covers van de game kan krijgen. Dit slaat ik dan op mijn database. 

**Web API**: Intersection Observer - Om te voor zorgen dat niet alles in 1 keer word ingeladen van covers\
**Public API:** IGDB API - om covers op te halen

