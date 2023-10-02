# User story
_De gebruiker wilt informatie kunnen vinden over Ink. En sponsor worden van de organisatie._

# Analyseren 

Onze opdracht was om voor Lama lama een one pager voor Project ink te maken. Dit zodat de kinderen een plek krijgen om te stralen maar ook om meer sponsoren te werven. De sprint begon met een briefing bij de opdrachtgever. Tijdens de briefing heb ik heel vaag aantekeningen gemaakt van de belangrijkste punten die gebruikt kunnen worden voor de debriefing.

![image](https://github.com/NBadeloe/proof-of-concept/assets/48018083/407d80a3-5ce8-47d8-a173-e461623ddf5e)


Na het gesprek is Milan met ons groepje gelijk gaan analyseren hoe wij dit project gingen aanpakken. wij hebben de debriefing opgesplitst, geschreven en deze naar de opdrachtgever gestuurd. 

<img width="502" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/3829f7c1-a53b-4ecc-a514-1443b739257d"> <br>
_ Debriefing _

## Opgeleverde design

De opdrachtgever had al een bestaande design, Wij hebben dit verdeeld per section zodat wij los aan onze eigen sections konden werken.

<img width="421" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/82778e86-4746-4c25-8574-19c6ad24f52f">
<img width="398" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/b1a01731-bb61-41db-91a2-69cc8e5b6f9f">

Ik heb voor de volgende onderdelen gekozen

![image](https://github.com/NBadeloe/proof-of-concept/assets/48018083/6b567694-acc1-49e8-9b1d-d42def4670a9)
![image](https://github.com/NBadeloe/proof-of-concept/assets/48018083/50ecb65b-5a88-4731-9c38-cbf80310405f)


## projectboard
Aan de hand van het verdeelde werk heeft Milan een project board gemaakt om de taken verder onder te verdelen binnen het groepje. 

<img width="1434" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/95089f18-006d-4de1-8ecf-5c0327deaa23"> <br>
_ Hier een screenshot van het gemaakte project board. _

# Ontwerpen 

De opdrachtgever heeft tijdens het gesprek uitgelegd dat het ontwerp wat zij hebben gemaakt vast stond en wij dit na konden maken maar dan met code. Aan ons was om animaties toe te passen en verschillende hover states aan de pagina mee te geven. Voor mijn onderdelen stond er al een ontwerp klaar. Hier in merkte ik op dat er veel info was wat zichzelf herhaalde. Mijn idee was om voor de legends een headless cms op te zetten zodat het beheren en tonen van de spelers eenvoudig gemaakt kan worden. Om te starten heb ik op basis van de bestaange gegevens uit het figma bestand een schets gemaakt van een datamodel.

![WhatsApp Image 2023-09-25 at 1 05 32 AM](https://github.com/NBadeloe/proof-of-concept/assets/48018083/c0271898-ff92-43a9-913a-a06b3b892414)

Na feedback heb ik er voor gekozen om de news content uit de repo te halen omdat het voor nu statisch ingeladen kan worden

![WhatsApp Image 2023-09-25 at 1 05 33 AM](https://github.com/NBadeloe/proof-of-concept/assets/48018083/6e02ba66-c718-4104-8d68-1ef19be83737)


# Bouwen
Voor mijn onderdelen was het heel vanzelf sprekened om de kaartjes in een carousel te zetten. De html code van de [legends section](https://github.com/NBadeloe/proof-of-concept/blob/000e4ef3043e7094563e2d0a8d952ff65cab647a/index.html#L139) en [stay up to date section](https://github.com/NBadeloe/proof-of-concept/blob/000e4ef3043e7094563e2d0a8d952ff65cab647a/index.html#L287) staan publiek op github, net als de [css](https://github.com/NBadeloe/proof-of-concept/blob/000e4ef3043e7094563e2d0a8d952ff65cab647a/style.css#L567). Zoals eerder vernoemd heeft een onderdeel herhalende info. Daarom heb ik voor de spelers een prismic repo aan gemaak zodat dit gerenderd kan worden uit de api van prismic. Het inladen via prismic kan voordelen hebben in bijv de laadtijd van een website. 

Voor meer uileg over prismic check [Intergreren](#intergreren)

# Integreren 
De opdrachtgever wilde dit project graag koppelen aan een CMS. In eerste instantie dachten wij dat die niet haalbaar was, toch hebben wij ervoor gekozen dit te proberen om hiermee te kunnen oefenen. Ik heb een Prismic opgezet waar de data ingezet kan worden die de opdrachtgever dan later daar zelf aan kan passen. Ik heb mijn teamgenoten meegenomen in het proces van de Prismic opzetten en dat te koppelen in onze website. 

![image](https://github.com/NBadeloe/proof-of-concept/assets/48018083/07c457be-f020-45cc-a321-cb5085da64ce)
Door gebruik te maken van deze code kunnen wij uit de Prismic de content halen die daar in wordt gezet. 

## Code prismic connectie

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
## prismic repo
![image](https://github.com/NBadeloe/proof-of-concept/assets/48018083/b84422d4-34a7-4320-87f5-825f504e853b)
![image](https://github.com/NBadeloe/proof-of-concept/assets/48018083/5569acd5-b74d-4f16-aa8e-9bd4fcc4def8)
![image](https://github.com/NBadeloe/proof-of-concept/assets/48018083/7103ce40-f3b2-49f3-963d-09cfaaaf75b3)


# Testen 
Omdat wij met z'n vieren samen werkten heb ik bij iedere keer dat er code werd gepusht de website getest. Er zijn veel conflicten geweest die onderdelen op de website stuk lieten gaan. Door iedere keer de hele website grondig te testen als er code werd toegevoegd heb ik veel stukken code kunnen fixen. 

Ook heb ik de code door de HTML validator gedaan. Hieruit kwamen redelijk wat problemen. 
<img width="1313" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/dd45a48a-db97-4ff7-8f47-3ffd34417bb7">
_Resultaten van de HTML validator_

Aan de hand van deze score heb ik de code aangepast zodat bijna alle errors verholpen waren. 





