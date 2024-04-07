<h2> Week 4 </h2> 
Door persoonlijke omstandigheden ben ik de eerste 4 weken afwezig geweest, daardoor begint mijn wiki bij week 4. Mijn groepje had al een concept bedacht voor de app. Een app waarbij gebruikers zichzelf kunnen matchen met musea's. Dit gebeurt door dat gebruikers een beoordeling geven aan schilderijen (verdrietige smiley tot blauwe smiley). de musea's waar deze schilderijen hangen krijgen ook en beoordeling. Deze rating is het gemiddelde van de beoordelingen die de gebruiker heeft gegeven van de schilderijen die daar hangen.  

Ik werk momenteel samen met Sem aan het maken van de schermen in Adobe XD. Sem was al begonnen met het maken van de schermen, en samen hebben we deze aangepast. We kijken eerst naar de navigatiebalk, bespreken wat hierin moet staan en hoe we dit het meest logisch kunnen positioneren. We kiezen ervoor om de balk te verplaatsen van bovenaan het scherm naar onderaan het scherm, zodat de gebruiker gemakkelijker kan navigeren omdat de knoppen dichterbij zijn. Ook vinden we dit logischer, omdat de meeste apps het op deze manier doen en dit bekend is bij de meeste gebruikers. De manier van het beoordelen hebben we ook aangepast naar smileys in plaats van duim iconen. 


![schermen xd](https://github.com/Liamvanbart1/team1/assets/120382078/58d0178e-9b50-48dc-a3d0-f5ada0dc4d8e)


![image-2](https://github.com/Liamvanbart1/team1/assets/120382078/b590b4f0-09a3-4a17-bbfd-c3acfc4de47b)



We hebben ook aan het logo gewerkt, we hebben er voor gekozen om en pantheon icoon te gebruiken met daaronder de tekst "pantheon" in een Grieks font. Verder hebben we gekeken naar welk kleur palet goed past bij onze app. Uiteindelijk hebben we voor en bordeaux rode achtergrond gekozen en de vormgeving van de smileys nog en laatste keer aangepast. Ook hebben we bepaald welke schermen er nodig waren met welke content daarin en deze vervolgens uitgewerkt in XD.

![image 3](https://github.com/Liamvanbart1/team1/assets/120382078/acad2bc0-7c58-46ed-90d1-c345bef4ae3d)

 

Mijn klasgenoten hebben me ook geholpen met het installeren en gebruiken van meerdere dingen die we nodig hadden zoals mongo db en npm om de website locaal te kunnen runnen. 


<h2> Week 5 </h2> 
Deze week zijn we begonnen met het schrijven van de code. Ik ben begonnen met het coderen van de homepage in html en css, dit heb ik gedaan met gebruik van veel flexboxen en classes. Ik ben begonnen door en image in het midden van de pagina te zetten met daaronder de rating smileys en daarboven en header met het logo. Helemaal onderaan de pagina heb ik de navbar toegevoegd, deze had ik al eerder gemaakt en kwam nu handig van pas. 

We hebben ook goed nagedacht over de achtergrond, het was erg lastig om en mooie achtergrond zelf te coderen dus hebben via de website: https://www.svgbackgrounds.com/set/free-svg-backgrounds-and-patterns/ en erg mooie pasende achtegrond gevonden die makkelijk te implementeren was in onze website. We hebben nog met onze docent gebrobeert om deze svg zelf om te schrijven naar onze eigen code maar daar kwamen we niet uit.

Ik ben ook begonnen aan het maken van de likes-page en de musea-page, De vormgeving voor deze twee paginas is bijna het zelfde. Boven aan de pagina's is een searchbar met sorteer opties te zien. Ik heb de vormgeving hiervoor gemaakt met door research te doen op plekken zoals codepen en w3schools en daaruit de juiste informatie te gebruiken om de searchbar te maken. De main content op de likes page zijn de schilderijen met tekst er naast en de gegeven rating. Dit heb ik gedaan door en div te maken die like-box heet, dit is de container met de div's text-content en smiley-likepage-image. Dit heb ik met display flex en align-items:flex-start; naast elkaar laten staan zodat de afbeelding links komt te staan met de tekst in het midden en rechts de smiley:

![img7](https://github.com/Liamvanbart1/team1/assets/120382078/b587f08a-680f-4ee9-8b0d-10f9eb95ebcc)


Om de p's in de div apart te stylen heb ik gebruik gemaakt van pseudoclasses zoals :first-child en :last-of-type. De achtergrond van de like-box div heb ik en border radius gegeven en en witte achtergrond gegeven, op deze manier ontstonden er mooie tekst vakken met afbeelding beschrijving en rating.


```
.text-content p:first-of-type {
    font-weight: 600;

}


.text-content p:last-of-type {
    font-style: italic;
}
```
 
Dit is hoe de Teskt box met afbeeldingen er uiteindelijk uit is komen te zien: 

![image4](https://github.com/Liamvanbart1/team1/assets/120382078/e29eb2d7-ef6b-4fba-88c8-830e426ce5b3)


De musea page moest ook tekst boxen krijgen die praktisch het zelfde zijn als op de like page maar ik heb de namen van de classes moeten veranderen zodat ik deze wel apart kon stijlen van de likes page als dat later nog nodig blijkt te zijn. De content die op de paginas komt wordt ingevuld door de back-enders.

![image 5](https://github.com/Liamvanbart1/team1/assets/120382078/2463db63-35bf-4021-8cf3-66c1335a8a6e)

<h2> Week 6 </h2> 

In week 6 heb ik de de puntjes op de i gezet, ik heb voornamelijk de manier waarop ik de flexboxes had opgebouwd verandert naar en logischere indeling met behulp van de docent Berry. Ook heb ik met Dylan gekeken naar hoe hij het beste zijn back end kan implenteren met mijn vormgeving. 

Ik had nog en probleem waarbij ik ruimte moest creeren tussen de navbar en de laatste div bij de likes en musea page. toen herrinderde ik mij dat Sanne van FED mij en trukje had geleerd om dit op te lossen. Ik had en div aangemaakt en deze de class empty space gegeven. Vervolgends heb ik deze class tussen de navbar en de div van de like box in de html gezet. In de css heb ik deze class en height gegeven van 6em. Hierdoor onstond er en goede ruimte tussen de navbar en de div.

``` 
<div class="empty-space"> 

    .empty-space {
Height: 6em; 
}

```
Ik heb ook bij de homepage een aanpassing gemaakt waarbij de beschrijving niet meer in de foto te zien was maar in een tekstvak er onder. Dit heb ik gedaan door en div te maken die heet artwork-discription binnen in de parent artwork-container, hiervoor heb ik nieuwe css gemaakt zodat de afbeelding en text netjes eruit ziet: 

``` 

<div class="artwork-container">
            <% const randomArtworkIndex = Math.floor(Math.random() * artwork.arts.length); %>
            <!-- Hier de afbeelding van het kunstwerk, indien beschikbaar -->
            <img src="/uploads/<%= artwork.arts[randomArtworkIndex]._id %>.jpg" alt="<%= artwork.arts[randomArtworkIndex].kunstwerk %>">
            <div class="artwork-description">
                <p> <%= artwork.arts[randomArtworkIndex].kunstwerk %></p>
                <p> <%= artwork.arts[randomArtworkIndex].artiest %> - <%= artwork.arts[randomArtworkIndex].jaartal %></p>
                <p> <%= artwork.museum %>, <%= artwork.locatie %></p>

            </div>
        </div>

/* Home page */
.artwork-container {
    position: relative;
    text-align: center;
    border: none;
    justify-content: space-between;
}

.artwork-container img {
    display: block;
    /* Zorg ervoor dat de afbeelding een blokelement is */
    width: 100%;
    /* Laat de afbeelding de volledige breedte van de container innemen */
    height: 25em;
    object-fit: cover;
    /* Behoud de aspect ratio van de afbeelding en bedek de container */
    border-radius: 1em 1em 0em 0em;
}



.artwork-description {
    display: flex;
    flex-direction: column;
    gap: 0.3em;
    padding: 1.3em 1em;
    text-align: left;
    background-color: #F9F7EF;
    color: #000000;
    border-radius: 0em 0em 1em 1em;
    height: fit-content;

}

.artwork-description p:first-child {
    font-weight: bold;
}


.artwork-description p:nth-child(3) {
    font-style: italic;

}

``` 
![image 6](https://github.com/Liamvanbart1/team1/assets/120382078/d9b640b5-9361-4204-b503-3e9a07441d21)

De reden voor deze verandering was voornamelijk omdat bij sommige schilderijen de beschrijving de tekst slecht leesbaar werd.

<h2> week 7 </H2> 
Deze week heb ik veel gekeken naar bestaande paginas die ik al gemaakt had en hoe ik deze kan optimalizeren en mooier kan maken. Ik heb er bijvoorbeeld voor gekozen om de witruimte tussen de afbeeldingen en de tekst boxen te veranderen naar dat de afbeelding rechts onder en boven 90 graden terwijl ze links boven en onder de zelfde border radius hebben als de tekstbox. Dit ziet er visueel en stuk beter uit. Ook heb ik de witruimtes tussen de p's nog en keer aangepast zodat deze er geod uitzien ongeacht hoeveel tekst er in de tesktbox staat. Dit heb ik gedaan door op de .text-box een flex-direction:column; en justify-content:space-between;. Eerst lukte mij en berry het niet in de les maar later ben ik zelf nog uitgekomen, de oplossing was en stuk simpeler dan verwacht. 



```
<div class="like-box">
            <img src="/uploads/<%= artwork._id %>.jpg" alt="<%= artwork.kunstwerk %>">
            <div class="text-content">
                <p><%= artwork.kunstwerk %></p>
                <p><%= artwork.museum %> - <%= artwork.locatie %></p>
                <p><%= artwork.artiest %> <%= artwork.jaartal %></p>
            </div>
            <div class="smiley-likepage-image">
                <img src="./svg/smiley<%= artwork.beoordeling %>.svg" alt="Smiley Score <%= artwork.beoordeling %>">
            </div> 
        </div>

 
![img9 ](https://github.com/Liamvanbart1/team1/assets/120382078/40ddef68-9e56-430b-ac72-80f99ee171d5)

.like-box {
    display: flex;
    align-items: flex-start;
    /* Plaats de inhoud aan de bovenkant van de .like-box /
    color: #000;
    background-color: #fff;
    border-radius: 1em;
    margin: 1em;
    overflow: hidden;
    height: 8em;
    / Verberg eventuele overflow om te voorkomen dat de .like-box de pagina uitrekt /
}

.like-box img {

    width: 5em;
    height: 100%;
    / Neem de volledige hoogte van de .like-box in /
    border-radius: 1em 0em 0em 1em;
    margin-right: 10px;
    object-fit: cover;
    / Behoudt de aspect ratio en vult de afbeelding in de beschikbare ruimte /
}

.smiley-likepage-image img {
    position: absolute;
    right: 0.8em;
    margin-top: 1em;
    width: 1.7em;
    height: 1.7em;
}

.text-content {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 1em 0em 0.5em 0em;
    / Verwijder de padding om te voorkomen dat de tekstvak de achtergrond van de .like-box overschrijdt */
    margin: 0;
    height: 6em;
    width: 13em;
}
.text-content p:first-of-type {
    font-weight: 600;

}



.text-content p:last-of-type {
    font-style: italic;


}

```

Verder heb ik nog en hoop kleine details aangepast tot dat ik compleet tevreden was met de vormgeving van de paginas.

<h2> Week 8 </h2> 
Deze week ben ik begonnen aan het afmaken van de create account page, hierbij was het te bedoeling dat de gebruiker 2 fotos selecteerd nadat hij ze gegevens heeft ingevuld zodat het zijn account al een basis van informatie heeft voor de backend. De fotos moesten onder elkaar afgebeeld worden met 2 naast elkaar. Ook moesten deze fotos pas te zien zijn wanneer de gebruiker op next step heeft gedrukt. Ik heb er voor gekozen om de gebruik te maken van hoe de html pagina was ingedeeld, dit was namelijk met 2 ID's: #firstPartForm en #secondPartForm. Bij #secondPartForm is zijn de afbeeldingen te zien die de gebruiker moet kiezen. Ik heb dus een link gemaakt die om en knop heen zit zodat de hele knop gedrukt kan worden. Vervolgends heb ik deze knop gelinkt aan het tweede gedeelde van de form (#secondPartForm) waar de gebruiker 2 fotos kan kiezen. Ik heb ook een div genaamt:"viewport" toegevoegd die om de #firsPartForm hebben gedaan en in de css gezecht .viewport { height:100vh;}. Dit zorgt ervoor dat ongeacht je resolutie alleen het gedeelde in de div wordt laten zien. Voor dat de gebruiker op "next step" drukt is de #secondPartForm niet te zien. Ik heb ook in de css: html{ scroll-behaviour:smooth; }  gezet zodat hij soepel naar beneden scrollt in plaats van naar beneden schiet. 

```
<a href="#secondPartForm">
         <button class="indexButton" id="showSecondPartButton" type="button">
          Next Step
         </button>
/a>

.viewport {
height: 100vh; 
}

```

Ik heb ook nog er voor gezorgd dat de smileys niet bewegen ongeacht de groote van de beschrijving. Soms verplaatsen deze als de tekst in de beschrijving te lang zijn. Ik heb dit opgelost door position:fixed te zitten op de div met en z-index van 9999. Hierdoor sweeft deze boven alle andere content en kan hij dus niet verplaatst worden. 

```
.rating-form {
    position: fixed; 
    bottom: 8.5em; 
    left: 0;
    width: 100%; 
    display: flex;
    justify-content: center;
    z-index: 9999; 
}

.rating-smiley {
    width: 4em;
    height: auto;
    cursor: pointer;
    padding: 0.8em;
}

button {
    appearance: none;
    -webkit-appearance: none;
    -moz-appearance: none;
    border: none;
    background: none;
    padding: 0;
    margin: 0;
    display: inline-block;
}

<form action="/home" method="post" class="rating-form">
            <input type="hidden" id="artworkId" name="artworkId" value="<%= artwork.arts[randomArtworkIndex].kunstwerk %>"> <!-- Verborgen veld om het ID van het huidige kunstwerk door te geven -->
            <button type="submit" data-rating="super-dislike" name="rating" value="-2"> 
                <img class="rating-smiley" src="svg/smiley-2.svg" alt="Boos">
            </button>
            <button type="submit" data-rating="dislike" name="rating" value="-1">
                <img class="rating-smiley" src="svg/smiley-1.svg" alt="Verdrietig">
            </button>
            <button type="submit" data-rating="neutral" name="rating" value="0">
                <img class="rating-smiley" src="svg/smiley0.svg" alt="Neutraal">
            </button>
            <button type="submit" data-rating="like" name="rating" value="1">
                <img class="rating-smiley" src="svg/smiley1.svg" alt="Blij">
            </button>
            <button type="submit" data-rating="super-like" name="rating" value="2">
                <img class="rating-smiley" src="svg/smiley2.svg" alt="Heel Blij">
            </button>
        </form>

```
