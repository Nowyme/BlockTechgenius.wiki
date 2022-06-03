## Research
Voor de deployment ben ik op zoek naar applicatie die mijn app kan hosten op een online server. Ik heb voor dit project al een aanbeveling gekregen van school om Heroku gebruiken maar ik was benieuwd naar andere provider. Ik ben opzoek gegaan naar de verschillende functionaliteiten en nadelen van deze applicaties. 

### Heroku
Voordelen
* Heroku is makkelijk in gebruik Node, Java en PHP
* Heroku is gratis in gebruik
* Het is gebruiksvriendelijk om een app online te zetten

Nadelen
* Heroku kan prijzig zijn wanneer je professionele applicatie wilt deployen 
* Je kan geen static IP krijgen als je niet Heroku Enterprise subscription hebt

### Render
Nadelen
* Render heeft ook een gratis tier
* Intergratie met Github om app automatisch te deployen


Nadelen
* Render is best nieuw waardoor er minder add-ons beschikbaar zijn
* Server hosting van Render zijn maar op paar plekken in de wereld


### Mijn keus
Ik heb uiteindelijk voor Heroku gekozen omdat dat fijn werkt met Node en daarnaast is het een aanbeveling van docenten. Ik vind Heroku ook heel erg makkelijk in gebruik door het UI en je kan makkelijk je apps deployen. Daarnaast is het gratis en voor dit project is het meer dan genoeg. 

### Live zetten
Ik heb de documenten gevolgd van [Heroku](https://devcenter.heroku.com/articles/git). Hierin staan alles wat je weten om het te installeren. 
1. Ik heb eerst een account aangemaakt bij Heroku
2. Heroku CLI geïnstalleerd 
3. Git add, commit en push naar Heroku


### Problemen met live zetten
Tijdens het installeren en deployen ben ik een paar problemen tegen gekomen:
* Heroku kon geen verbinding maken met de database(MongoDB). Ik heb dit opgelost door mijn database IP te whitelisten voor iedereen. Dit is privacy gevoelig en is voor nu even de oplossing.
* Mijn .env file worden niet mee gepush waardoor ik een error had op Heroku. Ik heb dit opgelost door handmatig de env in Heroku toegevoegd.


