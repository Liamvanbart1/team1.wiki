Dit is de wiki van Dylan Abrahams van Team 1 van Project Tech Blok 3 Klas 2. Hierin vertel ik over mijn ervaring met het project, wat allemaal gelukt of mislukt is en wat ik allemaal heb geleerd. In week 1 en 2 zijn we alleen maar bezig geweest met opdrachten en theorie dus we beginnen bij week 3.



<h2>Week 3:</h2>

Deze week hebben we een definitief thema dat we willen toepassen op onze matchingsite: Kunst & Musea. We gaan dus een database maken met kunst, waar de bijhorende gegevens bij zitten zoals de naam, de artiest, het museum, het jaartal etc. De bedoeling is dat je 1 kunstwerk op je scherm ziet en dat je kan bepalen hoe leuk je deze vind op een schaal van 1 tot 5, 1 voor saai, 5 voor geweldig. Ik heb een beetje geoefend op codepen met het schrijven van een algoritme. Dit is alleen niet met een database maar met een JSON bestand (maar dan los in de JavaScript). Het was gelukt om een werkend systeem te maken maar er werden wel nieuwe variabelen voor de musea aangemaakt. Hier zal ik dus later een oplossing voor moeten vinden zodat het werkt met een database. Later in de week is het mij gelukt om mijn website te verbinden met MongoDB. Ik kan al data posten naar de database dmv een formulier.

<h2>Week 4:</h2>

Ik heb afgelopen week samen met mijn team ons gezamelijke website laten werken met nodemon, express, dotenv etc. Nu kunnen we de data uit MongoDB ophalen en ook posten. Nu kunnen we beginnen met onze eigen onderdelen. Ik ga de main funcite maken voor het kiezen van een museum. 
Het idee: je krijgt 1 kunstwerk op je scherm te zien met de bijhorende data, deze kan je dan een rating geven. Je kan kiezen tussen slecht, saai, neutraal, goed en geweldig. Tot nu toe kan ik 1 willekeurige data document laten laden, ik ga een knop toevoegen waardoor hij de volgende zou laden zonder dat hij een gaat loopen. Ik heb nu een knop die ervoor zorgt dat het volgende kunstwerk in de database wordt laten zien. Wanneer het 20ste document wordt geladen, begint hij weer bij document 0. Volgende week ga ik proberen om deze op een random volgorde te laten afspelen.
 
 
<h2>Week 5:</h2>

Het is mij gelukt om een knop toe te voegen die je naar het volgende kunstwerk brengt. Voor nu heb ik een 'Volgende' knop. Later wordt deze vervangen met de 5 keuzes die bepalen hoe leuk de gebruiken het kunstwerk vindt. De volgende dag is het me gelukt om de data te laten zien in een random volgorde. Verder heb ik geprogrammeerd dat als je 20 keer op de 'Volgende' knop drukt dat je dan naar een andere pagina gaat. Als een kunstwerk al voorbij is gekomen, wordt deze niet nog een keer afgespeeld. De volgende stap is om plaatjes toe te voegen. Voor elk kunstwerk is een plaatje die erbij wordt laten zien. De plaatjes zijn niet in de database, want MongoDB slaat alles als document op. Ze kunnen alleen tekst opslaan. Ik heb alle afbeeldingen van kunst in een /uploads folder gezet en heb elke afbeelding de naam gegeven van het ID van het kunstwerk op MongoDB. In het EJS bestand worden de plaatjes opgehaald met <%= art._id %>.jpg wat ervoor zorgt dat het ID wordt opgeroepen met .jpg er achter, wat ervoor zorgt dat de afbeelding wordt opgeroepen. Als laatste is het gelukt om mijn pagina te combineren met die van de frontenders. Ik heb mijn code toegepast op hun HTML en CSS en deze werkt. Het enige wat we moeten veranderen zijn de beoordelingsknoppen. De frontenders hadden img's gebruikt, maar ik had een button gebruikt. Dit moeten we dus nog oplossen.


<h2>Week 6:</h2>

Deze week moest ik de data die we hadden in onze database opnieuw indelen. Onze data was ingedeeld per kunstwerk. Elk kunstwerk had een eigen ID, museum, artiest en jaartal. Het probleem daarbij is dat ondanks sommige kunstwerken hetzelfde museum hebben, ze niet als hetzelfde museum worden geregristeerd omdat ze niet hetzelfde ID hebben. De data wordt ingedeeld per museum. Elk museum heeft een naam en een array, in die array komen alle kunstwerken van dat museum met de bijhorende data. Nu de code nog. Het kunstwerk, jaartal en artiest worden nu in een aparte array ingeladen, dus de code waarmee deze data wordt opgehaald moet worden veranderd. Ik had vaak het probleem dat alleen het eerste kunstwerk per museum werd ingeladen, of dat alleen de naam van het museum wordt ingeladen zonder de rest van de data. Uiteindelijk was het gelukt. Het willekeurige kunstwerk wordt bepaald door eerst het museum te randomizen en daarna het kunstwerk te randomizen. Nu dat we random kunstwerken in kunnen laden is de volgende stap om ze een beoordeling te kunnen geven. Ik heb per kunstwerk een nieuw variabel aangemaakt in de database genaamd 'Beoordeling'. Deze staat standaard op 0, maar wordt door de smileys op het homescherm veranderd naar een nummer tussen -2 en 2. Niet leuk is negatief getal, leuk is positief getal, 0 is neutraal. Elke smiley heeft een eigen value en daarmee wordt bepaald welke beoordeling elke smiley zou geven aan het kunstwerk.



<h2>Week 7:</h2>

De homepagina is zo goed als af, alleen de CSS moet nog worden afgemaakt. Als volgende pagina ben ik begonnen aan de likes page. Hierin zie je elk kunstwerk die je een beoordeling hebt gegeven, met de bijhorende data en de smiley die je hebt gegeven. Ik heb een ForEach gebruikt die alle musea ophaalt en een ForEach die alle kunstwerken per musea ophaalt. Dit ging gelijk goed. Alleen de smileys moeten nog. Ik heb de smileys in de folder vernoemd naar hun waarde zodat ze kunnen worden opgehaald met de data van de beoordeling. Als het kunstwerk een beoordeling van -2 heeft, zou het boze gezichtje erbij staan, want deze svg heet -2 en wordt opgehaald met './svg/smiley<%= artwork.beoordeling %>.svg'. Nu de musea pagina. Hier zie je een overzicht van alle musea. Deze worden opgehaald met een ForEach. Met deze pagina is het de bedoeling dat ze op volgorde worden laten zien van beoordelingen. Elke beoordeling van elk kunstwerk per museum wordt bij elkaar opgeteld en het gemiddelde wordt per museum berekend. Voor nu hebben we een placeholder waarop staat wat de gemiddelde beoordeling per museum is. Bijvoorbeeld als de kunstwerken van het museum -1, -2, 0 en 2 hebben gekregen is de gemiddelde beoordeling van dat museum -0.25. Als laatste ben ik deze week bezig geweest met filteren. Met de zoekbalk op de musea pagina en de likes pagina kun je nu filteren op de naam van het museum, het kunstwerk, de artiest en het jaartal.

 
<h2>Week 8:</h2>

Deze week ben ik begonnen met de volgorde van de musea op de musea pagina. De musea zijn nu op volgorde van best beoordeeld tot slechtst beoordeeld. Ik heb ditzelfde ook gedaan voor de likes pagina. Dit was iets moeilijker, want de kunstwerken zitten in een array binnen het museum, deze heb ik nu in dezelfde array gezet met server.js en in de ejs pagina worden ze allemaal met artwork.(variabel) opgeroepen. 





