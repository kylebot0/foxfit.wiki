## Vak criteria
### WAFS
#### Criteria
- De code bevat geen syntaxfouten en is netjes opgemaakt
    - **HOE:** Linter en uitleg in de readme, zodat we allen dezelfde syntax gebruiken.
    - **WAAROM:** Zodat de code onderhoudbaar is door meerdere personen en bugs makkelijker te vinden zijn.
- Code is correct gescoped en opgedeeld in modules die overeen komen met het actor diagram
    - **HOE:** Van elke herbruikbare functie maken wij een module, hiermee voorkomen wij dubbele code. 
    - **WAAROM:** Hierdoor worden de requests kleiner en zal de pagina sneller opgehaald kunnen worden, daarnaast schrijven wij ook geen dubbele code.
- JSON data kan met een asynchrone request worden opgehaald uit een API
    - **HOE:** Via onze eigen gemaakte API, maken wij asynchrone requests om de data op te halen. Daarna kunnen wij die data gebruiken om de grafieken te renderen.
    - **WAAROM:** Normaal kon dit alleen met een SQL query gedaan worden, maar als je dit op de frontend doet gaat het een stuk slomer. Dit doen wij daarom op de server. Zodat het op de frontend alleen afgehandeld hoeft te worden met een fetch.
- JSON data kan, al dan niet met een micro library, client side in de HTML worden gerenderd.
    - **HOE:** Met D3 laden we de data in. Daarna word het ook gerendered met D3.
    - **WAAROM:** Dit gaat een stuk sneller op de client side dan op server-side.
- Routing & states kunnen, al dan niet met een micro library, worden gemanaged
    - **HOE:** Binnen het dashboard gebruiken wij een hashrouter om zo verschillende grafieken te laten zien.
    - **WAAROM:** Hierdoor hoeft de statische pagina niet steeds geserveerd te worden aan de client. Dit verbruikt minder data.
- De user flow en object / class flow zijn visueel gemaakt
    - **HOE:** De user flow is visueel gemaakt in het interaction diagram. 
    - **WAAROM:** Dit geeft een beter overzicht van wat de user doet, of waar de user zich bevindt.
- De interface bevat feedback naar de gebruiker op het moment dat er gewacht moet worden op het laden van data

### CSS to the rescue
#### Criteria
- You can show that CSS can be used for more than just styling web pages.
    - **HOE:** CSS wordt voor meer toegepast in de grafiek voor de kinderen.
    - **WAAROM:** Dit geeft een betere ervaring voor de kinderen, waardoor zij het ook beter begrijpen.
- You can show that you can use the cascade, inheritance and specificity in your project
    - **HOE:** Wij gaan een standaard stylesheet gebruiken voor alle paginas, maar ook aparte stylesheets voor specifiekere projecten.
    - **WAAROM:** De code is hierdoor beter onderhoudbaar en bespaart veel tijd door minder code te schrijven
- Is interactivity enhanced within the given CSS scope?
    - **HOE:** Bij de grafieken voor de kinderen is het interactief.
    - **WAAROM:** Kinderen zullen doordat het interactief is de applicatie meer gaan exploreren, waardoor ze meer te weten komen over de data.

### Browser-technologies
#### Criteria
- Student kan de core functionaliteit van een use case doorgronden
    - **HOE:** De core functionaliteit kunnen wij doorgronden, deze staat verder toegelicht in de debriefing.
    - **WAAROM:** Hierdoor zullen wij de core functionaliteit echt gaan uitwerken voor de opdrachtgever.
- Toegankelijkheid: De user experience is goed
- Readme: In de beschrijving van het project staat een probleemdefinitie, hoe het probleem is opgelost en een uitleg van de code.
    - **HOE:** Het probleem is verder uitgelicht in de debriefing, en daar staat ook in hoe wij dit gaan oplossen.
    - **WAAROM:** Doordat we het probleem toelichten, is het makkelijker om het probleem ook op te lossen, hier zijn we meer gefocust op.

### Progressive web apps
#### Criteria
- Er is een Service Worker geïmplementeerd; Enkele statische bestanden worden gecached en geserveerd door de Service Worker
    - **HOE:** (Extra)
    - **WAAROM:** (Extra)

### Web-design
#### Criteria
- Student laat zien hoe de Exclusive Design Principles zijn toegepast in het ontwerp.
    - **HOE:** (Komt later)
    - **WAAROM:** (Komt later)
- Readme: In de beschrijving van het project staat de opdracht uitgelegd, is het probleem duidelijk beschreven en hoe het probleem is opgelost.
- Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon.
    - **HOE:** Wij zullen een user scenario schrijven van zowel het kind als de zorgverlener.
    - **WAAROM:** Dit is om een beter beeld van het doel te krijgen.
- De student kan een test opzetten.
    - **HOE:** (komt later)
    - **WAAROM:** (komt later)
- De student kan testresultaten toepassen om een ontwerp te verbeteren.
    - **HOE:** We hebben het zo ver het ging met Annette getest en besproken. Nu het lastig is om met de gespecialiseerde zorgverleners te testen is dit the next best thing. Zij heeft wel veel contact gehad met de zorgverleners en is goed op de hoogte van wat zij graag willen en hoe zij het product gaan gebruiken.

