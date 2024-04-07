Dit is de wiki van Dylan Abrahams van Team 1 van Project Tech Blok 3 Klas 2. Hierin vertel ik over mijn ervaring met het project, wat allemaal gelukt of mislukt is en wat ik allemaal heb geleerd. In week 1 en 2 zijn we alleen maar bezig geweest met opdrachten en theorie dus we beginnen bij week 3.



<h2>Week 3:</h2>

Deze week hebben we een definitief thema dat we willen toepassen op onze matchingsite: Kunst & Musea. We gaan dus een database maken met kunst, waar de bijhorende gegevens bij zitten zoals de naam, de artiest, het museum, het jaartal etc. Wij maken ons product voor kunstliefhebbers die weinig kennis hebben over de kunst/musea die in Nederland te vinden is. De bedoeling is dat je 1 kunstwerk op je scherm ziet en dat je kan bepalen hoe leuk je deze vind op een schaal van 1 tot 5, 1 voor saai, 5 voor geweldig. Ik heb een beetje geoefend op codepen met het schrijven van een algoritme met Codepen.

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/b281e990-6bc3-442b-8efc-88719a8f50c3)



Dit is alleen niet met een database maar met een JSON bestand (maar dan los in de JavaScript). Het was gelukt om een werkend systeem te maken maar er werden wel nieuwe variabelen voor de musea aangemaakt. Hier zal ik dus later een oplossing voor moeten vinden zodat het werkt met een database. Later in de week is het mij gelukt om mijn website te verbinden met MongoDB. Ik kan al data posten naar de database dmv een formulier.


 
 
<h2>Week 4:</h2>

Ik heb afgelopen week samen met mijn team ons gezamelijke website laten werken met nodemon, express, dotenv etc. Nu kunnen we de data uit MongoDB ophalen en ook posten. Nu kunnen we beginnen met onze eigen onderdelen. Ik ga de main funcite maken voor het kiezen van een museum. Wanneer deze functie af is, dan ga ik beginnen met een overzichtpagina waarin je je beoordeelde kunst kan filteren en sorteren. 
 
 
Lijst van kunstwerken op volgorde van de database. 

<img src="https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/063b131e-e137-4b4c-9f40-05892e1844f8" alt="image">
 


Het idee: je krijgt 1 kunstwerk op je scherm te zien met de bijhorende data, deze kan je dan een rating geven. Je kan kiezen tussen slecht, saai, neutraal, goed en geweldig. 

Ik heb in MongoDB een lijst gemaakt met data die in server.js wordt opgehaald met ```const collectionArt = client.db(process.env.DB_COLLECTION2).collection(process.env.DB_NAME2);``` deze collections worden verbonden met MongoDB via het .env bestand
In de database is er per document 1 kunstwerk, waarin er een ID, de naam, de artiest, het museum en het jaartal te zien is.

Tot nu toe kan ik 1 willekeurige data document laten laden, ik ga een knop toevoegen waardoor hij de volgende zou laden zonder dat hij een gaat loopen. Ik heb nu een knop die ervoor zorgt dat het volgende kunstwerk in de database wordt laten zien. Wanneer het 20ste document wordt geladen, begint hij weer bij document 0. Volgende week ga ik proberen om deze op een random volgorde te laten afspelen.
 
 
<h2>Week 5:</h2>

Het is mij gelukt om een knop toe te voegen die je naar het volgende kunstwerk brengt. Voor nu heb ik een 'Volgende' knop. Later wordt deze vervangen met de 5 keuzes die bepalen hoe leuk de gebruiken het kunstwerk vindt. De volgende dag is het me gelukt om de data te laten zien in een random volgorde. 
 
Willekeurige data, de volgende knop is in deze afbeelding al vervangen met de smileys

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/1fe9fef6-d1de-461b-a306-aff41c63f00a)



Verder heb ik geprogrammeerd dat als je 20 keer op de 'Volgende' knop drukt dat je dan naar een andere pagina gaat. Als een kunstwerk al voorbij is gekomen, wordt deze niet nog een keer afgespeeld. De volgende stap is om plaatjes toe te voegen. Voor elk kunstwerk is een plaatje die erbij wordt laten zien. De plaatjes zijn niet in de database, want MongoDB slaat alles als document op. Ze kunnen alleen tekst opslaan. Ik heb alle afbeeldingen van kunst in een /uploads folder gezet en heb elke afbeelding de naam gegeven van het ID van het kunstwerk op MongoDB.

Alle afbeeldingen met de namen van hun IDs in een folder

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/15d2d1e0-19cc-49f1-a1d1-11e09a40f6f0)


In het EJS bestand worden de plaatjes opgehaald met ```<%= art._id %>.jpg``` wat ervoor zorgt dat het ID wordt opgeroepen met .jpg er achter, wat ervoor zorgt dat de afbeelding wordt opgeroepen. Als laatste is het gelukt om mijn pagina te combineren met die van de frontenders. Ik heb mijn code toegepast op hun HTML en CSS en deze werkt. Het enige wat we moeten veranderen zijn de beoordelingsknoppen. De frontenders hadden img's gebruikt, maar ik had een button gebruikt. Dit moeten we dus nog oplossen.
 
Het homescherm met CSS
![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/fe8a1699-b882-472f-81b7-921e2fd2cf34)
 
 
<h2>Week 6:</h2>

Deze week moest ik de data die we hadden in onze database opnieuw indelen. Onze data was ingedeeld per kunstwerk. Elk kunstwerk had een eigen ID, museum, artiest en jaartal. Het probleem daarbij is dat ondanks sommige kunstwerken hetzelfde museum hebben, ze niet als hetzelfde museum worden geregristeerd omdat ze niet hetzelfde ID hebben. De data wordt ingedeeld per museum. Elk museum heeft een naam en een array, in die array komen alle kunstwerken van dat museum met de bijhorende data.

Nu is er 1 document per museum ipv per kunstwerk, elk museum heeft nu de bijhorende kunstwerken met de data die daarbij hoort 
 
![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/fc03bbe1-baac-4afc-b091-c8be2d5e3b6c)

 
Nu de code nog. Het kunstwerk, jaartal en artiest worden nu in een aparte array ingeladen, dus de code waarmee deze data wordt opgehaald moet worden veranderd. Ik had vaak het probleem dat alleen het eerste kunstwerk per museum werd ingeladen, of dat alleen de naam van het museum wordt ingeladen zonder de rest van de data. Uiteindelijk was het gelukt. Het willekeurige kunstwerk wordt bepaald door eerst het museum te randomizen en daarna het kunstwerk te randomizen. 

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/cd73a9ea-036d-464e-930b-4d1892671f9b)
 
Nu dat we random kunstwerken in kunnen laden is de volgende stap om ze een beoordeling te kunnen geven. Ik heb per kunstwerk een nieuw variabel aangemaakt in de database genaamd 'Beoordeling'. Deze staat standaard op 0, maar wordt door de smileys op het homescherm veranderd naar een nummer tussen -2 en 2. Niet leuk is negatief getal, leuk is positief getal, 0 is neutraal. Elke smiley heeft een eigen value en daarmee wordt bepaald welke beoordeling elke smiley zou geven aan het kunstwerk.

Ik heb de nachtwacht een blije smiley gegeven waardoor de beoordeling nu op 1 staat
![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/98223adc-3bb2-4e55-a553-21822b10c8dc)




<h2>Week 7:</h2>

De homepagina is zo goed als af, alleen de CSS moet nog worden afgemaakt. Als volgende pagina ben ik begonnen aan de likes page. Hierin zie je elk kunstwerk die je een beoordeling hebt gegeven, met de bijhorende data en de smiley die je hebt gegeven. Ik heb een ForEach gebruikt die alle musea ophaalt en een ForEach die alle kunstwerken per musea ophaalt. 


![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/a75b18e8-98fa-4e5c-9623-02cdb9ea3dc8)
 
 
 
Dit ging gelijk goed. Alleen de smileys moeten nog. Ik heb de smileys in de folder vernoemd naar hun waarde zodat ze kunnen worden opgehaald met de data van de beoordeling. Als het kunstwerk een beoordeling van -2 heeft, zou het boze gezichtje erbij staan, want deze svg heet -2 en wordt opgehaald met ```./svg/smiley<%= artwork.beoordeling %>.svg```. 

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/ada14351-86ec-4489-b9a8-ccf3aa2a5dac)


Nu de musea pagina. Hier zie je een overzicht van alle musea. Deze worden opgehaald met een ForEach. Met deze pagina is het de bedoeling dat ze op volgorde worden laten zien van beoordelingen. Elke beoordeling van elk kunstwerk per museum wordt bij elkaar opgeteld en het gemiddelde wordt per museum berekend. Voor nu hebben we een placeholder waarop staat wat de gemiddelde beoordeling per museum is. Bijvoorbeeld als de kunstwerken van het museum -1, -2, 0 en 2 hebben gekregen is de gemiddelde beoordeling van dat museum -0.25. 

Overzicht van alle musea, de plaatjes zijn nog placeholders

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/d085061e-ba53-4b14-850a-062a226f838b)


Als laatste ben ik deze week bezig geweest met filteren. Met de zoekbalk op de musea pagina en de likes pagina kun je nu filteren op de naam van het museum, het kunstwerk, de artiest en het jaartal.

Als er in de zoekbalk Nachtwacht wordt getypt, komt dit verzoek ook in de URL, er wordt dan gefiltert op Nachtwacht

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/e53d2f57-b563-445f-9575-f2e4e49ab95a)


 
<h2>Week 8:</h2>

Deze week ben ik begonnen met de volgorde van de musea op de musea pagina. De musea zijn nu op volgorde van best beoordeeld tot slechtst beoordeeld. Ik heb ditzelfde ook gedaan voor de likes pagina. Dit was iets moeilijker, want de kunstwerken zitten in een array binnen het museum, deze heb ik nu in dezelfde array gezet met server.js en in de ejs pagina worden ze allemaal met artwork.(variabel) opgeroepen. 

De smileys zijn opvolgorde van meest blij naar minst blij

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/3bc59771-4cdc-4bfe-8801-89424a923a39)


Ik heb op de museapagina de data bijgewerkt. Ik heb voor elk museum een beschrijving toegevoegd en een afstand in kilometers. De afstand is helaas geen echte afstand, want we hebben met deze website geen toegang tot de daadwerkelijke locatie van de gebruiker. 


![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/e6cdd239-3c18-4ad9-b739-0ef2a97c8ba1)


Ik heb me deze week veel gefocust op het sorteren van de data op de likes en musea paginas. Als default worden alle kunstwerken/musea laten zien op volgorde van beoordeling van best beoordeeld naar slechtst beoordeeld. Op de likes pagina kun je nu sorteren op beoordeling, op naam van het kunstwerk, op naam van het museum, op jaartal van het kunstwerk en naam van de artiest. De meeste van deze gingen vrij makkelijk nadat ik de sorteer knop werkend had gemaakt. De sorteerknop had Ruben een paar weken terug al gemaakt maar er was nog geen backend functie voor. Als je op de sorteerknop drukt, krijg je je sorteeropties te zien en kun je deze selecteren. De data van het jaartal had ik moeten aanpassen omdat sommige kunstwerken geen vast jaartal hadden en "ca." voor het jaartal hadden staan. Dit heb ik eruit gehaald. 

Likes pagina gesorteerd op naam kunstwerk

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/24331120-559e-4671-8df6-cbd259082526)


Bij het sorteren op de musea pagina kun je sorteren op beoordeling (default), naam van het museum, afstand van het museum en naam van de locatie. Ik heb de code van de likespagina opnieuw gebruikt en verwerkt met wat ik ga sorteren op de musea pagina. Ik liep even vast bij de afstand omdat ik eerst de verkeerde naam in de code had gezet (ik schreef distance ipv afstand_km en kwam eer pas laat achter omdat de data toevallig al bijna goed gesorteerd was), maar nadat ik daar achter kwam was de enige waar ik nog wat moeite mee had de locatie van het museum, omdat deze bij de naam van het museum stond. Ik heb dus een extra variabel gemaakt genaamd locatie waarin ik de locaties had neergezet (Amsterdam, Rotterdam, Den Haag etc.)
 
Musea pagina gesorteerd op afstand

![image](https://github.com/DylanAbrahams/Dylan-ProjectTECH/assets/143963818/31c8fb5f-3162-49e4-a052-486727f369a7)


Als puntjes op de I heb ik wat nieuwe kunstwerken toegevoegd aan de database. Sommige musea hadden maar 2 kunstwerken en die werden daarom heel vaak laten zien op de homepagina. Nu heeft elk museum er minimaal 5. Verder heb ik de afbeeldingen allemaal toegevoegd die nog niet waren opgeslagen (Sem heeft deze paar afbeeldingen van het internet gehaald en ze de juiste resolutie gegeven. Dit zijn de afbeeldingen van de musea en die van de nieuwe kunstwerken. Ik heb ook de beschrijvingen van elk museum vertaald naar het Engels, want ons doelgroep is internationaal. De namen van de kunstwerken blijven wel Nederlands. Ik heb nog wat foutjes uit de website gehaald die te maken hadden met het veranderen van de data: het filteren met de zoekbalk op locatie werkte even niet omdat ik daar een nieuw variabel voor had gemaakt, sommige kunstwerken waren dubbel gebruikt en een paar afbeeldingen kwamen niet overeen met het kunstwerk etc.





