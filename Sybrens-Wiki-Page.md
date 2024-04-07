<h1>Wikki van Sybren Loos, Project tech (team 1)</h1>

Dit is de wikki van Sybren Loos van groep 1 voor project tech, blok 3. In deze wikki zal ik vertellen over de progressie die ik heb gemaakt in de weken van dit project en wat ik geleerd heb. We starten dit verhaal bij week 3. Dit is niet omdat week 1 & 2 onbelangrijk zijn, maar voor de lezer zullen ze niet van belang zijn. Dit komt omdat week 1 & 2 voornamelijk bestonden uit een kleine heropleiding rond javascript en een idee bedenken voor de casus die ons de rest van de weken bezig zou houden.

Dus nu zonder enkel extra getreusel, de rest van mijn weken:

<h2>Week 3,</h2>
deze week zat voornamelijk vol met een hele hoop experimenteren en instaleren van de belangrijke programma's die we later nodig zouden hebben. We starten alles af door eerst node.js te installeren en gelijk daarbij een aantal andere packages er bij te gooien, zoals nodemon, node en express. Dit ging toen nog in onze eigen github repository en niet in die van het team. Het was gelukkig erg simpel om uit te zoeken hoe dit moest aangezien er een goede guide in de github stond. Toen dit klaar was gingen we oefennen met een API die Ivo voor ons had gemaakt. Hier kregen we de eerste keer te maken met iets fetchen en een route aanmaken. Dit zouden later de bouwblokken worden waar we de rest van de site op konden bouwen. Dit konden we voor onszelf visueel maken door middel van postman. In deze week heb ik voornamelijk de opdrachten gevolgd die we kregen, zonder veel af te wijken van de standaarden die de leraren lieten zien. 

We hoefde hierbij ook nog niet heel zwaar na te denken over hoe we alles zo geruiksvriendelijk mogelijk konden maken aangezien we nog niet bezig waren met onderdelen waar gebruiker ooit in aanraking mee zouden komen. Wat we wel deden om onze eigen werkwijze zo efficient mogelijk te. Dit deden we door bijvoorbeeld in onze package nodemon server.js gelijk te stellen aan dev. Hiermee konden we makkelijk de server starten en herstarte die bij elke safe die we maakte. en stelde we een manier van werken en structuur vast die we met zijn allen konden volgen. een voorbeeld van de regel die we hadden ingesteld was om alle constanten van de packages bovenaan te zetten zodat we daar een lijst hadden van alle packages die gebruikt werden en de andere constanten zetten we onder de middleware. Ook zouden we voornamelijk constanten gebruiken en weinig/geen lets. Hiermee konden we met zijn alle makkelijk aan het werk gaan en goed mergen zonder dat er te grote problemen zouden ontstaan.

In deze week zijn we ook begonnen om met het gebruiken van mongoDb. Dit was gelukkig niet heel lastig aangezien er goede guides aangeboden werden door mongoDB zelf. De code heb ik zo goed als overgenomen van hun library zelf.

Om deze week samen te vatten. Het was een erg leerzame week waarbij we veel hebben geleerd over onderdelen die terug bleven komen in de rest van de weken. Hiernaast hebben we heel wat voorberijding gedaan voor de rest van de weken.

<h2>week 4,</h2>
In week 4 gingen we pas echt aan de slag met onze individuele onderdelen. Mijn onderdeel was een login en registreer systeem. Mijn eerste doel was om een formulier te maken en wat te kunnen sturen naar de server. Dit was gelukkig niet heel moeilijk aangezien Danny eerder die week liet zien hoe dat zo ongeveer moest. Ik heb geprobeerd de code zo simpel mogelijk te houden en had uiteindelijk voor het sturen naar de server maar 6 lijnen code nodig. Ik maakte een constant van bijde de username en password die ik uit mijn ejs bestand zijn body requesten en daarna heb ik met de tag insertone de text naar de server opgestuurd. Nadat ik dit klaar had was de basis van mijn registratie formulier zo goed als af.
Nadat ik daar klaar mee was ging ik door naar het inlog formulier. Dit vond ik een stuk moeilijker aangezien ik niet echt een idee had waar ik moest beginnen. Maar na wat zoeken online en wat logisch nadenken. bedacht ik dat ik in iedergeval kon kijken of ik informatie uit mongoDB terug kon halen. Dit lukte gellukig vrij snel aangezien we hiervoor al wat informatie hadden gekregen over fetchen en hoe dat er zo ongeveer uit zag. Hiernaast kon ik een deel van de code die ik voor mijn submision had gemaakt overnemen. Namelijk de code die de antwoorden requesten van de body van mijn login formulier. Nadat deze stappen klaar waren was het gewoon een simpel feit van de twee combineren om het wachtwoord te checken. Dit deed ik uiteindelijk door eerst de informatie uit de ingevulde login pagina te requesten, daarna te wachten op mijn collectie an als laatste te zoeken in die collectie naar de gebruikersnaam die ingevuld was. als die er in stond werd bij die gebruikersnaam gechecked of het wachtwoord die was ingevuld en het wachtwoord die bij de gebruikersnaam behoorde klopte met elkaar. Als alles goed was dan werd je door gestuurd naar de home pagina. Hiermee waren bijde de basis van mijn login en registreer pagina's af.

In deze week heb ik dus veel goede progressie gemaakt en heb ik hard kunnen werken aan mijn onderdeel. Ik heb wel het gevoel dat ik veel geluk heb gehad dat deze systemen vaak als voorbeelden terug kwamen bij de leraren waardoor ik een goed idee had welke weg ik moest nemen. Dit was niet zo bij de rest van mijn teamgenoten.

<h2>Week 5,</h2>
Deze week ging ik aan de slag met hashen en met validations. Dit was ondanks dat het erg makkelijk leek, knap lastig. Toen ik namelijk de code die in de library stond van bcrypt die ik zou gebruiken om de wachtwoorden te hashen ging er heel wat fout. De code zag er naar mijn mening prima uit en had het gewoon moeten doen. Ik kreeg telkens de foutmelding dat arts niet was gedifined maar ik had nergens in mijn route het woord arts staan. Nadat ik er een hele les mee bezig was geweest en het nog steeds niet werkte ging ik naar de rest van de backenders voor hulp. Samen keken we voor een tijdje naar de code die ik had geschreven. Maar na nog een uur er aan zitten en samen nog door lopen piekeren in de trein kwamen we er nog steeds niet achter hoe we de hash code aan de praat kon krijgen. Hierna ging ik eerst aan de slag met valideren van de login en registreer pagina. Dit deed ik omdat ik graag eerst dat onderdeel af wou krijgen zodat ik niet achter zou gaan lopen. Dit lukte gelukkig erg snel.

Dit heb ik gedaan door boven in een constante aan te maken met een aantal errors die op zouden kunnen komen en de messages die gestuurd moesten worden. 
De constante zagen er zo uit:

const validateRegistration = [
  body('username').notEmpty().withMessage('Username is required'),
  body('email').isEmail().withMessage('Invalid email'),
  body('phonenumber').notEmpty().withMessage('Phone number is required'),
  body('password').isLength({ min: 6 }).withMessage('Password must be at least 6 characters long')
];

Hier haal ik eerst uit het formulier in de body en geef aan wanneer ik mijn fout message wil sturen en wat er dan gestuurd moet worden. Hierna geef ik aan in mijn post naar registratie dat ik de validatie berichten mee gegeven. Nu bouw ik een if statement om aan te geven dat als er iets fout gaat dat er een validatie message word gestuur.

app.post('/register', validateRegistration, async (req, res) => {
  // Validate form data
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
      // If validation fails, render the registration form with errors
      return res.render('register', { errors: errors.array() });
  }

Dit was uiteindelijk het grootste wat ik deze week klaar heb gekregen. Uiteindelijk heb ik nog een tijdje aan het hashen gewerkt maar kreeg ik het niet voor elkaar om het werkend te krijgen. Ik heb wel nog progressie gemaakt en heb uiteindelijk een andere error message gekregen waarvan ik dacht dat het een verbetering was van de vorige. Hiermee kon ik wel met een goed gevoel de volgende week gehad aangezien ik goede progressie heb gemaakt met het voltooien van het login en registratie systeem.

<h2>week 6</h2>
In deze week heb ik eindelijk de hash code aan de praat gekregen. Het probleem waar ik in eerste instantie tegen aan liep was dat als je een wachtwoord invulde en die opstuurde naar de server dat ik dan de error kreeg: arts is not defined. Maar er was geen enkele keer arts te vinden in de code die ik had geschreven. uiteindelijk werkte de code nadat ik een message aan het eind van de code weg had gehaald die zou worden ingeladen zodra ik een gebruiker had toe gevoegd. Dit zag er zo uit:
async function adduser(req, res) {
  try {
    await client.connect();
    const username = req.body.username;
    const password = req.body.password;
    
    const hashedPassword = await bcrypt.hash(password, saltRounds);
    
    await collection.insertOne({ username, password: hashedPassword });
   
   
    res.send('Gebruiker toegevoegd');
   
    res.redirect('/');
  } catch (error) {
    console.error(error);
    res.status(500).send('Er is een fout opgetreden bij het toevoegen van de gebruiker');
  }
}
 Door uiteindelijk de res.send weg te halen werkte de code. Het werd me nooit helemaal duidelijk waarom de code daarna het begon met werken. Wat nog veel onduidelijker voor me was, was de foutmelding die ik kreeg. Die heeft er voor mijn gevoel een stuk langer ervoor gezorgd dat ik niet eerder een oplossing had kunnen vinden. gelukkig kon ik hierna eindelijk wel verder met het afmaken van het hashen. Dit was gelukkig nadat ik de foutmelding had opgelost niet het moeilijkste onderdeel en kon vrij snel gedaan worden. Hoe ik de code heb opgebouwd is zo:
Eer heb ik een stukje code geschreven die een constante maakt van het hashen van het wachtwoord. Dit deed ik door gebruik te maken van bcrypt zijn ingebouwde functies. We laten er met saltrounds, 10 keer overheen gaan om volledig het wachtwoord te versleutelen. Dit stuur ik daarna in de collectie door aan te geven dat ze dit met het wachtwoord moeten doen die ik uit de body haal.

      const hashedPassword = await bcrypt.hash(password, saltRounds);

      // Save user data to the database
      await collection.insertOne({ username, password: hashedPassword, email, phonenumber, images });

Dit moest ik weer ophalen en vergelijken in het login formulier. Dit deed ik zo:
      const hashedPassword = existingUser.password;
      const isPasswordCorrect = await bcrypt.compareSync(password, hashedPassword);

Hier zien we het stukje code die het wachtwoord voor ons vergelijkt met het gehashde wachtwoord die in de databank staat. Hier maar ik weer goed gebruik van bcrypt zijn ingewerkte functies.

<h2>week 7</h2>
In week 7 heb ik voornamelijk een tijdje gewerkt aan alle code die ik in de vorige code heb geschreven te checken en de anderen nog verder te helpen met hun onderdelen. Een aantal van de stappen die ik deze week heb gezet zijn: 
<ul>
<li>zorgen dat validatie ook werkte op het formulier waar je jouw gegevens kon veranderen.</li>
<li>zorgen dat het gehashde ww gecheked kan worden zodat het daarna veranderd kan worden</li>
<li>Een begin maken aan een extra sectie in het registratie formulier waar je alvast een preference kan geven aan de kunstwerken die je mooi vind</li> 
</ul>

In deze week heb ik dus voornamelijk samen met de andere teamgenoten gekeken naar de stukken waar onze stukken overlapte. Hier zorgde we ervoor dat we elkaars delen snapte en konden gebruiken. Dit was een leuk stuk samenwerking waar we gezamelijk aan onderdelen konden werken. Een perfect voorbeeld hiervan is hoe ik de hash code begreep en Liam de sesions goed begreep en we samen konden kijken naar hoe we data konden veranderen. Hierin konden we bijde onze expertises waar we afgelopen weken aan hebben gewerkt in een stoppen. 
Nadat we hier aan hadden gewerkt ging ik door naar plaatjes in het tweede onderdeel plakken van het registratie formulier. Dit bleek alleen een stuk moeilijker te zijn dan ik had verwacht. Onze database was namelijk op zo een manier opgebouwd dat alle kunstwerken en plaatjes binnen in een aray zaten die in een object zat. Hierdoor kon je niet simnpelweg een foreach functie schrijven. Hiermee zat ik voor een erg lange tijd mee te worstellen aangezien ik niet begreep waarom een functie die ik erg vaak had gebruikt om usernames op te halen uit de server niet werkte op de id's. Ik heb eerst nog een tijdje met een klasgenoot gesproken en gekeken naar hoe ik de ID's uit de server kon halen. Maar toen we na anderhalf uur niet met een oplossing konden komen stapte ik naar Danny toe. Die gaf aan dat ik gebruik kon maken van een for-in loop om in de objecten te komen zodat ik bij de ID's kon. Met deze informatie ging ik naar de volgende week toe en moest ik kijken hoe ik deze informatie ging gebruiken om mijn doel te berijken.

<h2>week 8</h2>
In deze week heb ik de extra stap bij het submision systeem gemaakt. Dit ging eerst helemaal niet goed. Nadat ik had gehoord dat ik moest kijken naar for in loops ben ik dat uit gaan proberen. Maar ik kwam er niet echt verder mee. Ik kon uiteindelijk voor elkaar krijgen om plaatjes op de website te krijgen maar ik wou ook graag de ID mee sturen met de gebruiker. Dit was het plan omdat je dan aan iedere individiuele gebruiker de ID van jouw voorkeurende schilderijen koppellen. Hier sprak ik later nog over met Danny die uiteindelijk met een makkelijkere optie dan met de for-in loop werken. Namelijk met map. De code kwam er dan zo uit te zien:

    const allIds = museumData.flatMap(artwork => artwork.arts.map(art => art._id));
    res.render('register', { name, allIds }); // Pass allIds to the template

Hiermee maken we een nieuw constant waar we alle kunststukken in een array worden gezet. Nu kon ik gewoon alles met een res.render naar de register orute sturen en kon ik daar gebruik gaan maken van alle ID's. Hiermee kon ik heel simpel alle id's pakken die nodig had en in er in zetten. Hiermee hoefde ik alleen nog een stukje code te schrijven waardoor ook de ID's mee worden gestuurd.
Dat gebeurt hier:

  const { username, password, email, phonenumber, images } = req.body;

  try {
      const hashedPassword = await bcrypt.hash(password, saltRounds);

      await collection.insertOne({ username, password: hashedPassword, email, phonenumber, images });

Hiermee halen we de plaatjes op en inserten we die samen met de rest in de server. Hiermee was mijn omderdeel voledig af. 
In dit project heb ik dus gewerkt aan:
<ul>
<li>een registreer systeem die data naar de server stuurt</li>
<li>Een login systeem die de data checked en inlogd op een bepaald account</li>
<li>Het hashen van wachtwoorden</li>
<li>Het valideren van de fomrulieren en error messages maken</li>
<li>Het installeren van alle packages</li>
<li>images in het submision systeem zetten.</li>
</ul>
