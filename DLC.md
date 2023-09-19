# Analyseren 
## Opdracht
De opdracht bestaat uit het maken van een loveable one-page website voor Ink. De pagina moet bestaan uit verschillende geanimeerde onderdelen waarin het verhaal van Ink duidelijk weergegeven wordt. Ook moet er een sponsor pagina worden ontworpen en gecodeerd.

## User story
_De gebruiker wilt informatie kunnen vinden over Ink. En sponsor worden van de organisatie._


## Aanpak
Allereerst ben ik op gesprek geweest bij de opdrachtgever. Hier heb ik de opdracht besproken met Jort en Willem. De opdracht bestond uit een one-pager voor een loveable brand dat Willen op de markt heeft gezet. Bij de opdrachtgever heb ik vragen gesteld over wat de bedoeling was van de opdracht, wie de doelgroep was en hoe zij de opdracht gerealiseerd wilde hebben. Door de juiste vragen te stellen is het mij duidelijk geworden wat er moest gebeuren dit project. 

Na het gesprek ben ik met mijn groepje gelijk gaan analyseren hoe wij dit project gingen aanpakken. Ik heb een debriefing geschreven en deze naar de opdrachtgever gestuurd. 

<img width="502" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/3829f7c1-a53b-4ecc-a514-1443b739257d"> <br>
_ Debriefing _

Aan de hand van de debriefing en het gesprek met de opdrachtgever ben ik aan de slag gegaan met het uitzoeken hoe ik de website ging bouwen, wat voor animaties er in kwamen en wie welk onderdeel doet. Dit hebben wij genoteerd in het aangeleverde Figma bestand wat wij gekregen hebben van de opdrachtgever. 

<img width="430" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/ccff6cfb-a949-49c5-86e8-caff1b043012">
Een screenshot van het Figma bestand dat wij hebben gemaakt om de taken te verdelen. 

Aan de hand van het verdeelde werk heb ik een project board gemaakt om de taken verder onder te verdelen binnen het groepje. 

<img width="1434" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/95089f18-006d-4de1-8ecf-5c0327deaa23"> <br>
_ Hier een screenshot van het gemaakte project board. _

# Ontwerpen :nail_care:

## Het idee
De opdrachtgever heeft tijdens het gesprek uitgelegd dat het ontwerp wat zij hebben gemaakt vast stond en wij dit na konden maken maar dan met code. Aan ons was om animaties toe te passen en verschillende hover states aan de pagina mee te geven. Er moest ook een sponsor pagina komen waar de gebruiker zich kan aanmelden om het project te sponseren. Hier ben ik over na gaan denken en ik had al snel een idee in mijn hoofd wat betreft de animaties. In mijn onderdeel wordt er gebruik gemaakt van data die ingeladen wordt in de pagina. Dit wilde ik animeren op een manier waarop je kon zien hoeveel data er in zat. 

<img width="421" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/82778e86-4746-4c25-8574-19c6ad24f52f">
<img width="398" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/b1a01731-bb61-41db-91a2-69cc8e5b6f9f">


_Hier zie je het aangeleverde Figma bestand dat de opdrachtgever heeft gestuurd. _

## Schetsen
Om mijn animaties goed in kaart te brengen heb ik hier schetsen voor gemaakt. Ik heb deze animatie hetzelfde benaderd als een pagina waarbij de data nog ingeladen moet worden of niet bestaat. Hierdoor heb ik schetsen gemaakt voor de volgende onderdelen. 

### Empty state
Bij de empty state is te zien hoe de data nog niet is ingeladen in het ontwerp. 

<img width="906" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/7f64e4df-1a4d-473f-8183-7ad22599ce68">

### Loading state
In de loading state zie je hoe de data wordt ingeladen in het ontwerp. De gebruiker wordt meegenomen met de data en ziet het oplopen. Door deze visualisatie zal de gebruiker meer betrokken zijn met de data die ingeladen wordt. 
<img width="850" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/e1f27239-dd46-4405-afea-66325bfd80f5">

### Ideal state
In de ideal state is alle data ingeladen en heeft de gebruiker een volledig beeld van de nummers die er staan. 
<img width="796" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/4cb28f19-b6df-41b2-b5e6-ac3cf361507e">

# Bouwen :construction_worker:

### Allereest, het skelet
Om goed samen te kunnen werken en een duidelijke structuur te hebben dit project ben ik dit project begonnen met het maken van een skelet van de website. Hierbij heb ik alle sections benoemd, headings gestijlt, margins en paddings benoemd en de CSS variabelen er in gezet. 

``` CSS

/* Spacing */
    --innerSpacing: .5rem;
    --outerSpacing: 1rem;

h1 {
    font-family: var(--header-font);
    font-size: 5em;
    color: var(--justWhite);
    text-transform: uppercase;
}

h2 {
    font-family: var(--paragraph-font);
    font-size: 3.5em;
    color: var(--justWhite);
}

h3 {
    font-family: var(--paragraph-font);
    font-size: 2em;
    color: var(--justWhite);
}
```


```html
<body>
    <header>
        <nav></nav>
    </header>
    <section class="hero"></section>
    <section class="intro"></section>
    <section class="legends"></section>
    <section class="numbers"></section>
    <section class="sponsors"></section>
    <section class="story"></section>
    <section class="news"></section>
    <footer>
        <nav></nav>
    </footer>
</body>
```
_Hier is te zien hoe de basis is neergezet, iedereen kon hierbij mooi in zijn eigen section werken. Deze structuur staat ook gelijk met hoe wij het in Figma hadden opgebouwd._ 

## Code

### Numbers section
Mijn onderdeel was vrij complex, ik moest gebruik maken vaan veel SVG bestanden die allemaal op de juiste plek moesten staan. Ik heb hiervoor gebruik gemaakt van CSS grid. Met het grid heb ik de verschillende SVG's op de juiste plek gezet. Door veel gebruik te maken van `position: relative;` en `position: absolute;` heb ik het voor elkaar gekregen om alle componenten op de juiste plekken te krijgen. Om dit onderdeel responsive te maken heb ik lang na moeten denken. Ik heb geschetst om te kijken hoe het was om het onderdeel te draaien met 90 graden om het in de lengte weer te geven.

[schets 90 graden]
Hier heb ik geschetst hoe het er uit komt te zien als de content gedraaid is. 

[uitwerking 90 graden]
Hier is te zien hoe aan de hand van de schets ik de content heb kunnen draaien en verwerken in de website. 

Om de svg's responsive te krijgen heb ik een hulplijn insgeschakeld. Cyd heeft mij uitgelegd hoe ik met een variabele en verhoudingen de SVG's responsive op kan zetten zodat deze meeschalen met een berekening op de view width.

```CSS
.numbers-wrapper svg {
    width: calc(var(--ratio) * 100vw);
    height: auto;
    overflow: visible;
}
```
_Hier staat de CSS van de SVG waardoor de breedte meegaat. _

## Greensock  :green_heart:


``` javascript
gsap.to(".nr358", {
  scrollTrigger: {
    trigger: ".filled",
    start: "center center",
    // markers: true,
  },
  innerText: 358,
  duration: 3,
  ease: Power4.easeOut,
  snap: {
    innerText: 1,
  },
});
```
_De innertext optie binnen GSAP zorgt ervoor dat de getallen oplopen van 0 naar het juiste getal._

``` javascript
gsap.from(".filled", {
  scrollTrigger: {
    trigger: ".filled",
    start: "center center",
    // markers: true,
  },
  stagger: 0.4,
  duration: 3,
  ease: Power4.easeOut,
  "--variable": 1,
});
```
_In deze code pas ik door middel van een animatie een clip path aan binnen een path van de SVG, hierdoor wordt door een berekening de svg gevuld. Ook is dit heel makkelijk te vertalen in de verticale versie van dit onderdeel._

# Integreren :twisted_rightwards_arrows:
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

# Oplevering bij de opdrachtgever :office:

## Presenteren

Coming soon..

# Samenwerking :dancers:



