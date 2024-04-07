In deze wiki geef ik per week aan wat ik heb gedaan en hoe dit aansluit bij de competenties. De competenties die we tijdens dit project moeten leren zijn als volgt: 

* Oriënteren en begrijpen
* Verbeelden en conceptualiseren
* Prototypen en uitwerken
* Evalueren
* Samen ontwerpen


# Week 3
Hier begon het ontwerpproces voor onze applicatie we hebben allemaal 2 ideeën bedacht voor de matching applicatie en hebben vervolgens gestemd op het idee wat ons allemaal leuk en haalbaar leek. Hieruit is de matching applicatie voor het vinden van musea en kunst gekomen. Het doel van de applicatie is voor de gebruiker op een leuke en interactieve manier nieuwe kunst te ontdekken. Het idee is dat we een database aanmaken met daarin verschillende soorten kunst met informatie erbij zoals de stijl kunst, het museum, het jaartal en de locatie. Op basis hiervan kan de gebruiker filteren en bepaalde kunstwerken een rating geven. Deze rating heeft dan ook weer invloed wat voor kunst de gebruiker hierna ziet. 

Tijdens deze week hebben we verbinding gemaakt met een test database dit was een JSON bestand die je lokaal op je computer hebt. Tijdens het oefenenen hebben we gekeken hoe je data uit deze "database" kan weergeven en hier iets aan kan toevoegen en/of aanpassen later in de week hebben we zowaar verbinding gemaakt met onze eigen database in Mongodb hier is het mij gelukt om ook data weer te geven en toe te voegen.

De competenties die deze week naar voren zijn gekomen: 
Oriënteren en begrijpen, Verbeelden en conceptualiseren

# Week 4
Deze week zijn we voor het eerst begonnen met het verdelen van ons werk mijn taak is het opslaan van de gebruikers en deze data weergeven vanuit de database op bijvoorbeeld de accountpagina. Het is ook de bedoeling dat een gebruiker later zijn gegevens weer kan aanpassen. In eerste instantie leek het mij een goed idee om in onze individuele repositories de functies uit te werken en later samen te voegen hier werd ik al snel op ge corrigeert door Danny dit is namelijk juist niet wat je moet doen omdat dit ervoor zorgt dat je bij het samenvoegen aan het einde van het project waarschijnlijk tegen veel problemen aan gaat lopen. Daarom hebben we besloten om allemaal te gaan werken in onze team repositorie. De eerste uitdaging was alle uitleg volgen en tegelijkertijd de juiste packages installeren op de repositorie het is gelukt we hebben veel verschillende NPM packages geïnstalleerd onder andere: dotenv, ejs (de view engine), express, mongodb en nodemon. Tijdens de week was mijn eerste doel om data weer te geven uit de database op een pagina waarbij het dus belangrijk is om alleen de data weer te geven die ik wil. Dit is in eerste instantie gelukt alleen konden we dit nog niet koppelen aan een gebruiker. Danny gaaf aan dat we later in het project gebruik gaan maken van express sessions en dat je hiermee bijvoorbeeld kan opslaan welke gebruiker er ingelogd is. Wel heb ik nauw meegekeken met sybren omdat het inloggen van een gebruiker en het aanpassen van de account de gebruiker samen moet werken.

De competenties die deze week naar voren zijn gekomen: 
Verbeelden en conceptualiseren, Prototypen en uitwerken, Samen ontwerpen, Oriënteren en begrijpen



# Week 5
Deze week ben ik begonnen met het maken van mijn functie namelijk het registeren van een gebruiker zodat deze later weer kan inloggen. Het aanmaken van een gebruiker moet via een .post formulier waarin de gebruiker zijn gegevens invoert dit verliep redelijk alleen had ik wel moeite met het gebruiken van ejs code om de informatie op te halen. Wanneer de gebruiker iets invoerde liep ik vaak tegen de fout aan dat ik de gegevens niet goed met de post meestuurde, uiteindelijk is het gelukt door de route goed te maken en dus de gegevens mee te sturen die de server-code nodig heeft. Wanneer er een gebruiker aangemaakt wordt doe je dit met een functie die gebruik maakt van insertOne . Deze code heb ik gevonden in de crud operations van MongoDB. Tijdens deze week heb ik nauw samengewerkt met Syb die was namelijk bezig met het hashen van de data van de gebruiker dus het wachtwoord. Dit deed hij doormiddel van beCrypt. Om een of andere reden had hij een foutmelding Arts is not defined hier heeft hij zelf een tijd aan gezeten en daarna hebben we er samen nog naar gekeken maar zonder resultaat hopelijk lukt dit volgende week wel...

``await collection.insertOne({ username, password: hashedPassword, email, phonenumber, images });`` 

De competenties die deze week naar voren zijn gekomen: 
Prototypen en uitwerken, Samen ontwerpen, Oriënteren en begrijpen, evalueren

# Week 6
Deze week ben ik begonnen met Express sessions de eerste les van de week kreeg ik te horen dat het vrij makkelijk zou moeten zijn om dit te installeren en werkend te krijgen in eerste instantie leek mij dit dus ook zo. Toch had ik moeite met het begrijpen hoe de sessions werkte door hulp van de docenten en ChatGPT kreeg ik het wel werkend maar hoe en wat er precies gebeurde was in het begin van de week nog onduidelijk. Later in de week hadden we nog een les waarin het duidelijk werd wat sessions precies doet en wat het voordeel hieraan is ik had namelijk het idee om de ID van de gebruiker uit de url te halen wanneer deze zijn/haar account wil aanpassen. Danny had hier commentaar op en zei dat dit wel kan maar dat niet mooi is en ook niet beste manier daarom kon ik beter Sessions gebruiken hierin kan je dus als de gebruiker inlogt een globale variabele maken waarin je de ID van de gebruiker opslaat zodat je deze later weer kan gebruiken om bijvoorbeeld de bijpassende data uit de database te halen. Ik kreeg eerst een aantal foutmeldingen maar uiteindelijk is het gelukt om dit op te slaan in de Session in de vorm van `const users = await collection.findOne({ "_id": objectId }); res.render('account', {name, users });`

De competenties die deze week naar voren zijn gekomen: 
Prototypen en uitwerken, Samen ontwerpen, Oriënteren en begrijpen, evalueren


# Week 7
In deze week ben ik begonnen met het aanpassen van de data uit de database hiervoor heb ik op de account pagina een formulier toegevoegd met de actie post. In dit formulier kon de gebruiker zijn username, e-mail en telefoonnummer aanpassen de code die ik hiervoor gebruik is als volgt: `await collection.updateOne({ "_id": new ObjectId(objectId) }, { $set: newData });` waarbij de newData de body is met de nieuwe username etc.. `const newData = { username: req.body.username, email: req.body.email, phonenumber: req.body.phonenumber };`. Waar het in eerste instantie niet goed ging was het ophalen van de data uit de database voor de goede gebruiker uiteindelijk is dit gelukt op de volgende manier : `/edit/:userId` waarbij :userId gelijk stond aan ObjectID die ik eerder in de session had opgeslagen. Ik ben nog niet begonnen aan het aanpassen van het wachtwoord omdat dit weer gehasd moet worden en hier is Syb nog mee bezig. 

De competenties die deze week naar voren zijn gekomen: 
Samen ontwerpen, Oriënteren en begrijpen, evalueren


# Week 8 
Ineens is het week 8 we lopen goed op schema maar toch hebben we nog veel te doen bijna alle functies die we hadden bedacht werken maar de puntjes moeten nog op de I worden gezet. Ik ben begonnen met het aanpassen van het wachtwoord van de gebruiker dit is echter veel meer werk dan ik in eerste instantie had gedacht. Ik maakte vorige week gebruik van `/edit/:userId` in de post van mijn formulier maar hierdoor kreeg ik een foutmelding wanneer ik de ObjectID weer probeerde te gebruiken. Ik heb de post veranderd naar /account waarbij na het posten van het formulier dezelfde pagina dus opnieuw wordt geladen. Voor beveiliging heb ik het zo gemaakt dat de gebruiker zijn wachtwoord pas kan veranderen als hij eerst zijn oude wachtwoord correct invoert. Toen ik dit ging uitwerken moest ik eerst vragen aan Syb hoe het hashen van wachtwoorden werkt nadat hij dit had uitgelegd kon ik aan het werk door hulp van de docenten en ChatGPT heb ik een functie geschreven die de invoer van de gebruiker in de body hasht en dan vergelijkt met het oude wachtwoord als deze twee overeenkomen dan kan de gebruiker zijn wachtwoord veranderen zo niet dan krijgt hij/zij een foutmelding. Dit laatste stuk de foutmelding zorgt nog voor veel problemen wanneer ik de error message meegeef in de route laadt hij deze niet ookal is deze wel opgeslagen dus helaas kan dit alleen opgelost worden met een `return res.status(400).send('Incorrect old password');`  in plaats van een error message zoals bij de rest. Op vrijdagmiddag heb ik hier met Danny en Ivo nog zo'n 1,5 uur naar gekeken maar zonder succes. Uiteindelijk is het me wel zelf gelukt om de code werkend te krijgen. 

Hierna heb ik nog wat kleine dingen gedaan om extra punten te verzamelen. Onder andere het installeren van ESlint om onze server code te checken. Hieruit kwam wat oude code die uiteindelijk niet gebruikt werd. Dit heb ik hierna weggehaald.

<img width="1182" alt="image" src="https://github.com/Liamvanbart1/team1/assets/90309539/9182c913-a1e1-4df0-947a-c8616f2fc556">


De competenties die deze week naar voren zijn gekomen: 
Samen ontwerpen, Oriënteren en begrijpen, evalueren




