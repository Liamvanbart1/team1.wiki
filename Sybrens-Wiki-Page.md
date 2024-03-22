Dit is de wikki van Sybren Loos van groep 1 voor project tech, blok 3. In deze wikki zal ik vertellen over de progressie die ik heb gemaakt in de weken van dit project en wat ik geleerd heb. We starten dit verhaal bij week 3. Dit is niet omdat week 1 & 2 onbelangrijk zijn, maar voor de lezer zullen ze niet van belang zijn. Dit komt omdat week 1 & 2 voornamelijk bestonden uit een kleine heropleiding rond javascript en een idee bedenken voor de casus die ons de rest van de weken bezig zou houden.

Dus nu zonder enkel extra getreusel, de rest van mijn weken:

Week 3,
deze week zat voornamelijk vol met een hele hoop experimenteren en instaleren van de belangrijke programma's die we later nodig zouden hebben. We starten alles af door eerst node.js te installeren en gelijk daarbij een aantal andere packages er bij te gooien, zoals nodemon, node en express. Dit ging toen nog in onze eigen github repository en niet in die van het team. Het was gelukkig erg simpel om uit te zoeken hoe dit moest aangezien er een goede guide in de github stond. Toen dit klaar was gingen we oefennen met een API die Ivo voor ons had gemaakt. Hier kregen we de eerste keer te maken met iets fetchen en een route aanmaken. Dit zouden later de bouwblokken worden waar we de rest van de site op konden bouwen. Dit konden we voor onszelf visueel maken door middel van postman. In deze week heb ik voornamelijk de opdrachten gevolgd die we kregen, zonder veel af te wijken van de standaarden die de leraren lieten zien. 

We hoefde hierbij ook nog niet heel zwaar na te denken over hoe we alles zo geruiksvriendelijk mogelijk konden maken aangezien we nog niet bezig waren met onderdelen waar gebruiker ooit in aanraking mee zouden komen. Wat we wel deden om onze eigen werkwijze zo efficient mogelijk te. Dit deden we door bijvoorbeeld in onze package nodemon server.js gelijk te stellen aan dev. Hiermee konden we makkelijk de server starten en herstarte die bij elke safe die we maakte. en stelde we een manier van werken en structuur vast die we met zijn allen konden volgen. een voorbeeld van de regel die we hadden ingesteld was om alle constanten van de packages bovenaan te zetten zodat we daar een lijst hadden van alle packages die gebruikt werden en de andere constanten zetten we onder de middleware. Ook zouden we voornamelijk constanten gebruiken en weinig/geen lets. Hiermee konden we met zijn alle makkelijk aan het werk gaan en goed mergen zonder dat er te grote problemen zouden ontstaan.

In deze week zijn we ook begonnen om met het gebruiken van mongoDb. Dit was gelukkig niet heel lastig aangezien er goede guides aangeboden werden door mongoDB zelf. De code heb ik zo goed als overgenomen van hun library zelf.

Om deze week samen te vatten. Het was een erg leerzame week waarbij we veel hebben geleerd over onderdelen die terug bleven komen in de rest van de weken. Hiernaast hebben we heel wat voorberijding gedaan voor de rest van de weken.

week 4,
In week 4 gingen we pas echt aan de slag met onze individuele onderdelen. Mijn onderdeel was een login en registreer systeem. Mijn eerste doel was om een formulier te maken en wat te kunnen sturen naar de server. Dit was gelukkig niet heel moeilijk aangezien Danny eerder die week liet zien hoe dat zo ongeveer moest. Ik heb geprobeerd de code zo simpel mogelijk te houden en had uiteindelijk voor het sturen naar de server maar 6 lijnen code nodig. Ik maakte een constant van bijde de username en password die ik uit mijn ejs bestand zijn body requesten en daarna heb ik met de tag insertone de text naar de server opgestuurd. Nadat ik dit klaar had was de basis van mijn registratie formulier zo goed als af.
Nadat ik daar klaar mee was ging ik door naar het inlog formulier. Dit vond ik een stuk moeilijker aangezien ik niet echt een idee had waar ik moest beginnen. Maar na wat zoeken online en wat logisch nadenken. bedacht ik dat ik in iedergeval kon kijken of ik informatie uit mongoDB terug kon halen. Dit lukte gellukig vrij snel aangezien we hiervoor al wat informatie hadden gekregen over fetchen en hoe dat er zo ongeveer uit zag. Hiernaast kon ik een deel van de code die ik voor mijn submision had gemaakt overnemen. Namelijk de code die de antwoorden requesten van de body van mijn login formulier. Nadat deze stappen klaar waren was het gewoon een simpel feit van de twee combineren om het wachtwoord te checken. Dit deed ik uiteindelijk door eerst de informatie uit de ingevulde login pagina te requesten, daarna te wachten op mijn collectie an als laatste te zoeken in die collectie naar de gebruikersnaam die ingevuld was. als die er in stond werd bij die gebruikersnaam gechecked of het wachtwoord die was ingevuld en het wachtwoord die bij de gebruikersnaam behoorde klopte met elkaar. Als alles goed was dan werd je door gestuurd naar de home pagina. Hiermee waren bijde de basis van mijn login en registreer pagina's af.

In deze week heb ik dus veel goede progressie gemaakt en heb ik hard kunnen werken aan mijn onderdeel. Ik heb wel het gevoel dat ik veel geluk heb gehad dat deze systemen vaak als voorbeelden terug kwamen bij de leraren waardoor ik een goed idee had welke weg ik moest nemen. Dit was niet zo bij de rest van mijn teamgenoten.

Week 5, 
Deze week ging ik aan de slag met hashen en met validations. 



Competentie A. Oriënteren en begrijpen
Welke producteisen heb je verwerkt in het prototype? 
In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?
Welke oplossingen kun je gebruiken in de product?
Welke is het meest geschikt en waarom?
Competentie B. Verbeelden en conceptualiseren
Welke belangen van de eindgebruiker zijn verwerkt in het concept?
Welke keuzes heb je gemaakt om het ontwerp zinvol voor en passend te maken bij de doelgroep?
Competentie C. Prototypen en uitwerken
Hoe heb je de gekozen oplossingen verwerkt in het prototype?
Welke (team)afspraken en/of best-practices heb je daarbij gehanteerd?
Wat heb je gedaan om de functionaliteit en gebruiksvriendelijkheid te optimaliseren?
Competentie D. Evalueren
Voldoet je prototype aan de randvoorwaarden die zijn gesteld?
Hoe heb dit geëvalueerd (test, gebruikersonderzoek)?
Welke verbeteringen zou je in een volgende iteratie van het ontwerpproces willen doorvoeren?
Competentie E. samen ontwerpen
Tijdens de feedbacksessie

licht je jouw verslag toe aan je medestudenten (in jouw team) en de docent.
Stel je jouw feedbackvragen. Bepaal welke feedback bruikbaar is en verwerk dit in het verslag.
Geef je feedback aan je medestudenten. Geef constructieve feedback die bijdraagt aan het verbeteren van het eindproduct.
Stel hulpvragen aan je teamleden. Bij welke aspecten van jouw rol heb je hulp nodig?

week 4,
In deze week gingen we pas echt aan de slag met onderdelen bouwen. Ik zou het login en submision systeem maken. Maar hier moesten we eerst een mongoDB account aanmaken. Iedereen maakte individueel een server aan op mongoDB. Hierop zette ik snel een aantal voorbeeld gebruikers met een voornaam en een wachtwoord. Nadat ik dit had gedaan wilde ik er eerst voor zorgen dat ik alles kon fetchen. 
