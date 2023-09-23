# User story
_De gebruiker wilt informatie kunnen vinden over Ink. En sponsor worden van de organisatie._

# Analyseren 

Onze opdracht was om voor Lama lama een one pager voor Project ink te maken. Dit zodat de kinderen een plek krijgen om te stralen maar ook om meer sponsoren te werven. De sprint begon met een briefing bij de opdrachtgever. Tijdens de briefing heb ik heel vaag aantekeningen gemaakt van de belangrijkste punten die gebruikt kunnen worden voor de debriefing.

![image](https://github.com/NBadeloe/proof-of-concept/assets/48018083/407d80a3-5ce8-47d8-a173-e461623ddf5e)


Na het gesprek is Milan met ons groepje gelijk gaan analyseren hoe wij dit project gingen aanpakken. wij hebben de debriefing opgesplitst, geschreven en deze naar de opdrachtgever gestuurd. 

<img width="502" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/3829f7c1-a53b-4ecc-a514-1443b739257d"> <br>
_ Debriefing _

De opdrachtgever had al een bestaande design, Wij hebben dit verdeeld per section zodat wij los aan onze eigen sections konden werken.

<img width="430" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/ccff6cfb-a949-49c5-86e8-caff1b043012">
Een screenshot van het Figma bestand dat wij hebben gemaakt om de taken te verdelen. 

Aan de hand van het verdeelde werk heeft Milan een project board gemaakt om de taken verder onder te verdelen binnen het groepje. 

<img width="1434" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/95089f18-006d-4de1-8ecf-5c0327deaa23"> <br>
_ Hier een screenshot van het gemaakte project board. _

# Ontwerpen 

De opdrachtgever heeft tijdens het gesprek uitgelegd dat het ontwerp wat zij hebben gemaakt vast stond en wij dit na konden maken maar dan met code. Aan ons was om animaties toe te passen en verschillende hover states aan de pagina mee te geven. Voor mijn onderdelen stond er al een ontwerp klaar. Hier in merkte ik op dat er veel info was wat zichzelf herhaalde. Mijn idee was om voor de legends een headless cms op te zetten zodat het beheren en tonen van de spelers eenvoudig gemaakt kan worden. Om te starten heb ik op basis van de bestaange gegevens uit het figma bestand een schets gemaakt van een datamodel.

IMGGGGG
figma 
datamodel



_Hier zie je het aangeleverde Figma bestand dat de opdrachtgever heeft gestuurd. _


# Bouwen :construction_worker:
Voor mijn onderdelenn was het heel vanzelf sprekened om de kaartjes in een carousel te zetten. deze code is HIER te bekijken. Zoals eerder vernoemd heeft een onderdeel herhalende info. Daarom heb ik voor de spelers een prismic repo aan gemaak zodat dit gerenderd kan worden uit de api van prismic. Het inladen via prismic kan voordelen hebben in bijv de laadtijd van een website. 

Omdat ik al eerder met prismic heb gewerkt en er een interesse was vanuit de groep 
# Integreren 
De opdrachtgever wilde dit project graag koppelen aan een CMS. In eerste instantie dachten wij dat die niet haalbaar was, toch hebben wij ervoor gekozen dit te proberen om hiermee te kunnen oefenen. Nandita heeft een Prismic opgezet waar de data ingezet kan worden die de opdrachtgever dan later daar zelf aan kan passen. Zij heeft ons meegenomen in het proces van de Prismic opzetten en dat te koppelen in onze website. 

[Foto nandita uitleg]

Door gebruik te maken van deze code kunnen wij uit de Prismic de content halen die daar in wordt gezet. 

```Javascript
const repositoryName = 'projectink'
const accessToken = 'MC5aSTNldEJVQUFDb0FCNFFt.dSHvv71CND8t77-977-977-9Mzp377-9fjTvv73vv73vv73vv73vv73vv73vv71G77-977-9GO-_ve-_vWrvv718'
//roep de client(tussenlaag) aan en geef de repo naam en accestoken mee om in de api te kunnen werken
const client = prismic.createClient(repositoryName, { accessToken })
//als de connectie gemaakt kan worden haal dan alle data die als type speler heeft op
// voor elk databundel render het in de html als een speler card
const init = async () => {
    const players = await client.getAllByType('spelers')
``` 


# Testen :sparkles:
Omdat wij met z'n vieren samen werkten heb ik bij iedere keer dat er code werd gepusht de website getest. Er zijn veel conflicten geweest die onderdelen op de website stuk lieten gaan. Door iedere keer de hele website grondig te testen als er code werd toegevoegd heb ik veel stukken code kunnen fixen. 

Ook heb ik de code door de HTML validator gedaan. Hieruit kwamen redelijk wat problemen. 
<img width="1313" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/dd45a48a-db97-4ff7-8f47-3ffd34417bb7">
_Resultaten van de HTML validator_

Aan de hand van deze score heb ik de code aangepast zodat bijna alle errors verholpen waren. 





