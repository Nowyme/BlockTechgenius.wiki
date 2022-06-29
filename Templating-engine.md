## Templating engine

Voor dit project heb ik een templating engine gebruikt. Templating engine maakt mogelijk om data van de server naar de applicatie worden doorgeven. Het is een manier om HTML te schijven op een efficiënte manier. Er zijn veel template engine zoals React en Vue die veel gebruikt worden door professionals. In deze project test ik een paar template engine uit voor beginners. Ik heb naar een paar populaire templating engine gekeken zoals:
* EJS
* Pug

### Ejs
EJS is een template engine dat makkelijk is te gebruiken doordat het lijkt op Javascript. Je kan gelijk HTML schrijven zonder te struggelen. Alleen het kan soms best irritant zijn om steeds hetzelfde syntax te schrijven. Daarnaast is het handig om een plugin te installeren op VSC om zo de syntax beter te herkennen.

EJS is een <% syntax voor HTML. Hier is een eenvoudig voorbeeld:
```
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```
Voordelen
* Is makkelijk te gebruiken 
* Lijkt op javascript
* Goede error handeling

nadelen
* Syntax kan best vervelend zijn
* Geen support voor block waardoor je niet kan hergebruiken voor verschillende files
* EJS is moeilijk te lezen voor front-end designer die geen JS kunnen schrijven


### Pug
Pug is een krachtige template engine die sterk is beïnvloed door Haml. Pug voorheen "Jade" maar door trademark is het veranderd naar Pug. Pug is een clean template engine waarbij je geen haakjes of procenten hoeft te gebruiken bij het schrijven van HTML. Dit zorgt voor een mooie maar ook onoverzichtelijk code. Ik vind zelf niet leesbaar en misschien makkelijker voor bevorderen wanneer je weinig code wilt schrijven.

Pug is een schone syntax voor HTML. Hier is een eenvoudig voorbeeld:

```
doctype html
html(lang="en")
  head
    title= pageTitle
    script(type='text/javascript').
      if (foo) bar(1 + 5);
  body
    h1 Pug - node template engine
    #container.col
      if youAreUsingPug
        p You are amazing
      else
        p Get on it!
      p.
        Pug is a terse and simple templating language with a
        strong focus on performance and powerful features.
```

voordelen
* Hele korte syntax 
* Makkelijk te hergebruiken in PHP, Java en Python
* Werkt makkelijk met Python zonder veel kennis van HTML

nadelen
* meer voor bevorderen programmeurs als je weinig code wilt schrijven
* Niet overzichtelijk wanneer je grote code moet schijven
* Je kan sneller fout maken en is ook fout gevoelig waardoor je de fout moeilijk kan herleiden.
* Weinig hulp materialen of tutorials om waarmee ze Pug toepassen
* In team projecten is dit niet handig


### Mijn keuze

Pug is een clean maar onoverzichtelijke manier van HTML schrijven. Ik heb dit mee genomen in mijn beslissen om niet te gebruiken. Het is voor mij net een stapje te veel werk om alles te vertalen naar Pug. Wanneer ik een echte apps wil ontwikkelen dan wil ik liever React of Vue gebruiken omdat dat de standaard zijn voor professionals. 

Uiteindelijk heb ik voor EJS gekozen omdat dat makkelijk voor mij is om te leren en daarnaast gebruiken docenten dit ook en het is makkelijk om hun te volgen zonder dat je moet vertalen naar bijvoorbeeld Pug. Het is soms best wel vervelend om telkens % te typen maar het is makkelijk in gebruik en daarnaast staan veel tutorials in EJS.

