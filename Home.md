Welcome to the team1 wiki!

Sybren, Dylan, Liam, Sem, Ruben
Concept voor de Website:


Pantheon de applicatie voor kunstliefhebbers. Het doel van de applicatie is de gebruiker op een creatieve en interactieve manier bloot te stellen aan kunst. De gebruiker kan op basis van locatie en tijd een voorselectie maken vervolgens wordt de gebruiker kunst voorgeschoteld van verschillende stijlen en vormen. Denk hierbij aan schilderkunst, beeldhouwkunst, fotografie, grafische kunst, literatuur, dans, muziek, theater, film en video en installatiekunst.
 
Bronnen van inspiratie zijn de matching applicaties Tinder en Bumble. [ plaats afbeelding van beiden interfaces ] Bij deze applicaties krijg je een foto/video te zien en kan je snel beoordelen door naar links(niet leuk) en rechts te swipen(wel leuk). Een functie binnen onze applicatie werkt op dezelfde wijze. De gebruiker klikt op de optie verras mij en krijgt vervolgens foto's/video's te zien van verschillende vormen van kunst die in de buurt van zijn/haar locatie door middel van het swipen filtert de gebruiker als het ware door visuele stimulering. Hieruit komt een selectie en die kan de gebruiker vervolgens inzien



Job Stories:
1. Wanneer ik een mooi kunstwerk heb gevonden, wil ik daar meer van kunnen zien, zodat ik dezelfde soort kunst kan bewonderen.
2. Wanneer ik een geweldig kunstwerk heb gevonden, wil ik die op kunnen slaan, zodat ik op een andere dag die terug kan vinden.
3. Wanneer ik een specifiek kunstwerk wil bekijken, wil ik de locatie ervan kunnen vinden, zodat ik er rechtstreeks naartoe kan gaan en het kan bewonderen.
4. Wanneer ik kunst wil zien, wil ik de beste opties in mijn buurt kunnen vinden, zodat ik niet te ver hoef te reizen om het te zien.
5. wanneer ik de beste kunst wil zien, wil ik de hoogste beoordeelde musea kunnen vinden, zodat ik daar heen kan gaan.

Requirements list
- Een filter om dichtstbijzijnde kunst te vinden.
- Een filter om de best beoordeelde kunst te vinden.
- Een filter waar je kan kiezen wat voor een soort kunst je wilt zien.
- Een algoritme dat bepaald op basis van vorige antwoorden, wat de beste opties voor jouw zullen zijn.
- Een systeem om je favoriete kunstwerken op te slaan en terug te vinden.
- Een map systeem om te zien wat dichtbij is.
- Wat informatie over het kunstwerk/museum waar je naar toe gaat.
- Een inlogsysteem.
- Een profiel waar je wat informatie over jezelf neer kan zetten.


Wireframes:

Taakverdeling:
Sybren: inlog systeem
Dylan: Sorteer en filter systeem
Liam: Het koppelen van de opgeslagen data met een profiel
Sem: De vormgeving

De afspraken die we hebben gemaakt over onze javascript, html en css.
- We hebben besloten om direct samen te gaan werken in een vast bestand.
- We maken Sybren verantwoordelijk voor het pullen en mergen van code.
- 



We hebben een lijst van 20 kunstwerken en bijhorende data voor in de database

[
  {
    "kunstwerk": "De Nachtwacht",
    "museum": "Rijksmuseum, Amsterdam",
    "artiest": "Rembrandt van Rijn",
    "jaartal": "1642"
  },
  {
    "kunstwerk": "Het Meisje met de Parel",
    "museum": "Mauritshuis, Den Haag",
    "artiest": "Johannes Vermeer",
    "jaartal": "ca. 1665"
  },
  {
    "kunstwerk": "Sterrennacht boven de Rhône",
    "museum": "Van Gogh Museum, Amsterdam",
    "artiest": "Vincent van Gogh",
    "jaartal": "1888"
  },
  {
    "kunstwerk": "Zelfportret met bontkraag",
    "museum": "Rijksmuseum Twenthe, Enschede",
    "artiest": "Vincent van Gogh",
    "jaartal": "1889"
  },
  {
    "kunstwerk": "De Staalmeesters",
    "museum": "Stedelijk Museum, Amsterdam",
    "artiest": "Rembrandt van Rijn",
    "jaartal": "1662"
  },
  {
    "kunstwerk": "De Aardappeleters",
    "museum": "Van Gogh Museum, Amsterdam",
    "artiest": "Vincent van Gogh",
    "jaartal": "1885"
  },
  {
    "kunstwerk": "Compositie met rood, geel en blauw",
    "museum": "Gemeentemuseum Den Haag, Den Haag",
    "artiest": "Piet Mondriaan",
    "jaartal": "1927"
  },
  {
    "kunstwerk": "De Kus",
    "museum": "Stedelijk Museum, Amsterdam",
    "artiest": "Gustav Klimt",
    "jaartal": "1907-1908"
  },
  {
    "kunstwerk": "Nieuw Babylon",
    "museum": "Gemeentemuseum Den Haag, Den Haag",
    "artiest": "Theo van Doesburg",
    "jaartal": "1923"
  },
  {
    "kunstwerk": "Broadway Boogie Woogie",
    "museum": "Gemeentemuseum Den Haag, Den Haag",
    "artiest": "Piet Mondriaan",
    "jaartal": "1942-1943"
  },
  {
    "kunstwerk": "Zelfportret met een halsdoek",
    "museum": "Rijksmuseum, Amsterdam",
    "artiest": "Vincent van Gogh",
    "jaartal": "1887"
  },
  {
    "kunstwerk": "Zonnebloemen",
    "museum": "Van Gogh Museum, Amsterdam",
    "artiest": "Vincent van Gogh",
    "jaartal": "1889"
  },
  {
    "kunstwerk": "Amandelbloesem",
    "museum": "Van Gogh Museum, Amsterdam",
    "artiest": "Vincent van Gogh",
    "jaartal": "1890"
  },
  {
    "kunstwerk": "Slaapkamer in Arles",
    "museum": "Van Gogh Museum, Amsterdam",
    "artiest": "Vincent van Gogh",
    "jaartal": "1888"
  },
  {
    "kunstwerk": "De Redding van Neptunus",
    "museum": "Mauritshuis, Den Haag",
    "artiest": "Jacob Jordaens",
    "jaartal": "1667"
  },
  {
    "kunstwerk": "De Melkmeid",
    "museum": "Rijksmuseum, Amsterdam",
    "artiest": "Johannes Vermeer",
    "jaartal": "ca. 1658-1661"
  },
  {
    "kunstwerk": "De anatomische les van Dr. Nicolaes Tulp",
    "museum": "Mauritshuis, Den Haag",
    "artiest": "Rembrandt van Rijn",
    "jaartal": "1632"
  },
  {
    "kunstwerk": "Het Laantje van Middelharnis",
    "museum": "Museum Boijmans Van Beuningen, Rotterdam",
    "artiest": "Meindert Hobbema",
    "jaartal": "ca. 1689"
  },
  {
    "kunstwerk": "Het Laatste Oordeel",
    "museum": "Museum Boijmans Van Beuningen, Rotterdam",
    "artiest": "Hieronymus Bosch",
    "jaartal": "ca. 1482-1516"
  },
  {
    "kunstwerk": "De Brieflezende Vrouw",
    "museum": "Rijksmuseum, Amsterdam",
    "artiest": "Johannes Vermeer",
    "jaartal": "ca. 1663"
  }
]

