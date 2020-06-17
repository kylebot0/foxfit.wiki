## Pagina bewegingsgrafiek

#### Beweging vergelijken
![afb1](https://github.com/kylebot0/foxfit/blob/master/public/images/gifs/beweging_grafiek.gif)

De zorgverleners hadden een tool nodig om de beweging van het kind te bekijken. Hierbij moest het duidelijk zijn of het kind voortgang had of juist niet. Dit hebben wij opgelost door een dubbele stacked bar chart te maken met lichte, medium en zware activiteit. Aan beide kanten is een grafiek geplot met de corresponderende week. De weken kunnen aangepast worden in de header boven de grafiek. Daar staat een dropdown menu met alle weeknummers in, dit geldt ook voor de andere kant van de grafiek. 

In eerste instantie hadden wij hiervoor een line chart in gedachte, omdat je dan de voortgang makkelijker kon bekijken. Maar uit het onderzoek van de opdrachtgevers is gebleken dat line charts te moeilijk zijn voor de zorgverleners. Wij hebben ook nog naar andere opties voor grafieken gekeken, maar uiteindelijk hebben wij hierbij ook voor de bar charts gekozen, omdat deze voor de eindgebruikers goed te interpreteren zijn.

Daarnaast zijn er ook nog filters die toegepast kunnen worden, boven de twee grafieken staan de checkboxes: lichte, medium en zware activiteit. Op deze checkboxes kan geklikt worden. Zodra er op geklikt wordt, worden de filters toegepast. Dan worden de bars aangepast naar de filters. 

#### Datum en dag
![afb1](https://github.com/kylebot0/foxfit/blob/master/public/images/gifs/datum_beweging_grafiek.gif)

Bij het vergelijken van de beweging is het niet duidelijk welke datum de beweging plaatsvindt, dit wordt vooral alleen met de dag van de week aangegeven. Dit hebben wij veranderd door toe te voegen dat als je over de dag heen hovert dat je dan de datum van die dag te zien krijgt. Dit verandert ook mee als de week verandert wordt. 

#### Slider
![afb1](https://github.com/kylebot0/foxfit/blob/master/public/images/gifs/slider_beweging_grafiek.gif)

Om het vergelijken makkelijker te maken met de twee grafieken, hebben wij ervoor gekozen om een slider toe te voegen. Als je namelijk alleen kijkt naar de grafiek is het moeilijk te zien of de ene bar groter is dan de andere. Met de slider kan je op het scherm klikken bij een bar en dan komt er een slider tevoorschijn. Als er een week verandert wordt dan blijft de slider nog steeds staan, dit is om te kijken of er echt verschil is tussen de weken. De slider kan ook weggehaald worden door alleen op “R” te drukken.

## Gevoel
Een andere behoefte van de zorgverleners was om te kunnen zien of een kind zich beter of slechter voelt wanneer het minder of meer beweegt. Het is natuurlijk dan de vraag of het kind meer beweegt als het zich goed voelt, of dat een kind zich beter gaat voelen wanneer het meer beweegt. Zodoende wordt er s'ochtends en s'avonds een meting gedaan.

![afb1](https://github.com/kylebot0/foxfit/blob/master/public/images/gifs/gevoel_grafiek.gif)

In de onderste grafiek is op een schaal van 1 tot 10 het cijfer wat een kind geeft aan hoe hij/zij zich voelt waar te nemen. In de bovenste grafiek zie je hoeveel een kind over die dag heeft bewogen. Deze beweging is gelijk aan de grafiek van de beweging verdeeld in drie categorieën van intensiteit, respectievelijk licht, medium en zwaar. Met de selectievakjes die tevens fungeren als legenda kan aangepast worden welke categorieën worden weergegeven. Daarnaast kunnen deze allemaal uitgeschakeld worden, wanneer een zorgverlener de gevoelscijfers afzonderlijk wil bekijken.


Hieronder zie je nog dat wanneer de cursor zich over de verschillende staven beweegt, de precieze waarde en het label met de naam van het corresponderende dagdeel worden weergegeven.
![afb2](https://github.com/kylebot0/foxfit/blob/master/public/images/gifs/gevoel_hover_grafiek.gif)
#### 

## Dagdoelen
![afb1](https://github.com/kylebot0/foxfit/blob/master/public/images/gifs/scores_grafiek.gif)


De zorgverleners hadden momenteel al een grafiek waarin zij het aantal bewogen minuten konden zien, hier was het echter onduidelijk hoe het totaal aantal punten precies berekend werd. Als oplossing hebben wij een een grafiek gemaakt waar het dagdoel wordt geplot door middel van een lijn, hierbij worden staven gegenereerd op het behaalde aantal punten. Wanneer deze staaf boven de dagdoel-lijn verschijnt, krijgt deze een lichtblauwe kleur. Wanneer deze staaf onder de dagdoel-lijn verschijnt en het kind dus niet het benodigde aantal punten heeft behaald, krijgt de staaf een donkerblauwe kleur.

Wij hadden hier eerst gekozen voor groen, geel/oranje en rood. Hierbij stond groen voor meer punten behaald dan het dagdoel, geel/oranje stond voor net iets minder punten behaald dan benodigd en rood stond voor dat er flink te weinig punten waren behaald. Dit hebben wij later veranderd, omdat wij geen stoplicht effect voor de kinderen wilde creëren, elke soort van beweging is al goed en het kind moet niet het gevoel krijgen dat hij/zij verkeerd bezig is.



## Voor de kinderen
![afb1](https://github.com/kylebot0/foxfit/blob/master/public/images/gifs/kinderen_grafiek.gif)
![afb1](https://github.com/kylebot0/foxfit/blob/master/public/images/gifs/kinderen_hover_grafiek.gif)


Voor de kinderen was het momenteel lastig om de grafiek te begrijpen, wij moesten hier dus een kindvriendelijke versie voor maken. Bij deze grafiek hebben wij gekozen voor het hele andere look and feel, wij hebben hier ervoor gekozen om alles een stuk speelser te maken. Een kind ontdekt elke week een nieuwe planeet, wat een motivator kan zijn om goed zijn best te doen. Een raket vliegt van week naar week en zo kan het kind zijn progressie bijhouden. Wanneer een kind op de planeet klikt, verschijnt een grafiek met data over die week, hierbij kan hij/zij zien op welke dagen hij/zij genoeg heeft bewogen en op welke dagen hij/zij te weinig heeft bewogen. 

Omdat momenteel de trofee de grootste motivator was, hebben wij er voor gekozen om de trofee zowel boven de planeet als naast de grafiek weer te geven. Wanneer een kind op de grafiek pagina komt, verschijnen er enkele sterretjes achter de trofee om deze wat meer uit te lichten.

Helaas door corona hebben wij dit niet kunnen testen met een jong persoon, wij weten uiteindelijk nog niet of deze oplossingsrichting erg goed, of juist niet zal werken.

## Testen
Helaas was het door de coronacrisis en het feit dat de eindgebruikers mensen zijn die ademhalingsproblemen behandelen niet mogelijk onze grafieken met hen te testen. Zij hadden natuurlijk andere prioriteiten. Gelukkig hebben wij wekelijks onze ontwerpen aan Annette voor kunnen leggen. Zij heeft veel contact gehad met de begeleiders en uitvoerig met hen gesproken over wat zij prettig zouden vinden en wat zij graag veranderd zouden zien aan de huidige visualisaties. Met deze kennis heeft zij ons goed kunnen begeleiden en ons van duidelijke feedback kunnen voorzien. Zodoende hebben wij ondanks dit obstakel toch een product kunnen maken waar wij op durven vertrouwen dat het de begeleiders zal helpen om de kinderen goed te begeleiden gedurende het traject van zes weken. Daarnaast geldt dit project voornamelijk als Proof of concept en is het ook geen eindproduct wat in gebruik genomen hoeft te worden. 
