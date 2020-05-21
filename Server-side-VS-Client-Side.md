### Server side vs Client Side renderen

#### Inleiding

Voor het vak Progressive Web Apps gaan we een applicatie die Client Side was gerenderd ombouwen naar een server side gerenderde pagina. Om goed te kunnen begrijpen wat hier precies gebeurd wil ik weten wat nou precies het verschil is tussen deze twee manieren van renderen.

Sinds het begin van de tijd was de conventionele methode om uw HTML op een scherm te krijgen, het gebruik van server-side rendering. Het was de enige manier. U laadde uw .html-pagina's op uw server, vervolgens ging uw server en veranderde ze in nuttige documenten in de browsers van uw gebruikers. Je zou kunnen stellen dat websites tegenwoordig meer lijken op applicaties die zich voordoen als websites. Het web is gewoon een stuk geavanceerder dan vroeger.

#### Server side renderen

Hoe server-side rendering werkt
Server-side rendering is de meest gebruikelijke methode om informatie op het scherm weer te geven. Het werkt door HTML-bestanden op de server om te zetten in bruikbare informatie voor de browser.Telkens wanneer u een website bezoekt, doet uw browser een verzoek aan de server die de inhoud van de website bevat. Het verzoek duurt meestal maar een paar milliseconden, maar dat hangt uiteindelijk af van een groot aantal factoren:

- Uw internetsnelheid
- De locatie van de server
- Hoeveel gebruikers toegang tot de site proberen te krijgen
- Hoe geoptimaliseerd de website is
  (om er maar een paar te noemen)

Zodra het verzoek is verwerkt, krijgt uw browser de volledig gerenderde HTML terug en wordt deze op het scherm weergegeven. Als u vervolgens besluit om een ​​andere pagina op de website te bezoeken, zal uw browser opnieuw een verzoek om de nieuwe informatie indienen. Dit gebeurt elke keer dat u een pagina bezoekt waarvan uw browser geen gecachte versie heeft.

Het maakt niet uit of de nieuwe pagina maar een paar items heeft die anders zijn dan de huidige pagina, de browser zal om de hele nieuwe pagina vragen en alles vanaf de grond opnieuw weergeven.

#### Voordeel server side renderen

Het is super goed voor de SEO doordat de inhoud al aanwezig is voordat je hem hebt ontvangen. Hierdoor kunnen zoekmachines deze indexeren en prima doorzoeken. Dit is niet het geval bij client side renderen. (niet zo eenvoudig in iedergeval)

#### Nadeel server side renderen

Iedere pagina wordt compleet opnieuw geladen, ook al wordt er maar 1 woord aangepast. Hierdoor kan het super lang duren voordat de pagina is geladen. De website kan hier ontzettend sloom van worden.

#### Client Side renderen

Wanneer ontwikkelaars praten over rendering aan de clientzijde, hebben ze het over het renderen van inhoud in de browser met JavaScript. Dus in plaats van alle inhoud uit het HTML-document zelf te halen, krijg je een kaal HTML-document met een JavaScript-bestand dat de rest van de site via de browser zal weergeven.

Dit is een relatief nieuwe benadering voor het renderen van websites en het werd pas echt populair toen JavaScript-bibliotheken het begonnen op te nemen in hun stijl van ontwikkeling. Enkele opvallende voorbeelden zijn Vue.js en React.js.

```js

<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Example Website</title>
</head>
<body>
  <div id="root">
    <app></app>
  </div>
  <script src="https://vuejs.org"type="text/javascript"></script>
  <script src="location/of/app.js"type="text/javascript"></script>
</body>
</html>

```

Er zijn een aantal grote verschillen in de werking van client side renderen. Om te beginnen, in plaats van de inhoud in het HTML-bestand te hebben, heb je een container-div met een id van root. Je hebt ook twee scriptelementen direct boven de afsluitende body-tag. Een die de Vue.js JavaScript-bibliotheek laadt en een die een bestand met de naam app.js. laadt.

Dit is radicaal anders dan het gebruik van server-side rendering omdat de server nu alleen verantwoordelijk is voor het laden van het kale minpuntje van de website. De belangrijkste boilerplate. Al het andere wordt afgehandeld door een JavaScript-bibliotheek aan de clientside, in dit geval Vue.js en aangepaste JavaScript-code.

Als je alleen met de bovenstaande code een verzoek indient bij de URL, krijgt u een leeg scherm. Er hoeft niets te worden geladen omdat de daadwerkelijke inhoud moet worden weergegeven met JavaScript.

Om dat op te lossen, plaatst u de volgende coderegels in het app.js-bestand.

```js

var data = {
        title:"My Website",
        message:"This is an example of my new website"
      }
  Vue.component('app', {
    template:
    `
    <div>
    <h1>{{title}}</h1>
    <p id="moreContent">{{message}}</p>
    <a v-on:click='newContent'>Link</a>
    </div>
    `,
    data: function() {
      return data;
    },
    methods:{
      newContent: function(){
        var node = document.createElement('p');
        var textNode = document.createTextNode('This is some more content from the other.html');
        node.appendChild(textNode);
        document.getElementById('moreContent').appendChild(node);
      }
    }
  })
  new Vue({
    el: '#root',
  });

```

Als u nu de URL bezoekt, ziet u dezelfde inhoud als in het voorbeeld aan de serverside. Het belangrijkste verschil is dat als je op de link op de pagina klikt om meer inhoud te laden, de browser geen nieuw verzoek aan de server zal doen. Je geeft items weer met de browser, dus deze gebruikt in plaats daarvan JavaScript om de nieuwe inhoud te laden en Vue.js zorgt ervoor dat alleen de nieuwe inhoud wordt weergegeven. Al het andere wordt met rust gelaten.

Dit is veel sneller omdat je slechts een heel klein deel van de pagina laadt om de nieuwe inhoud op te halen, in plaats van de hele pagina te laden.

Er zijn echter enkele compromissen met het gebruik van client-side rendering. Omdat de inhoud niet wordt weergegeven totdat de pagina in de browser is geladen, zal SEO voor de website een hit worden. Er zijn manieren om dit te omzeilen, maar het is niet zo eenvoudig als bij het renderen op de server.

Een ander ding om in gedachten te houden is dat uw website / applicatie niet kan laden totdat ALLE JavaScript naar de browser is gedownload. Logisch, want het bevat alle inhoud die nodig is. Als uw gebruikers een trage internetverbinding gebruiken, kan dit de aanvankelijke laadtijd een beetje lang maken.

#### Voor en nadelen van de verschillende aanpak

Voordelen voor de serverside:

- Zoekmachines kunnen de site crawlen voor betere SEO.
- De eerste pagina wordt sneller geladen.
- Geweldig voor statische sites

Nadelen aan serverside:

- Frequente serververzoeken.
- Een algehele trage paginaweergave.
- Herladen van volledige pagina.
- Niet-rijke site-interacties.

Voordelen voor clientside

- Rijke site-interacties
- Snelle website-rendering na de eerste keer laden.
- Ideaal voor webapplicaties.
- Robuuste selectie van JavaScript-bibliotheken.

Nadelen aan clientside:

- Lage SEO indien niet correct geïmplementeerd.
- De eerste keer laden kan meer tijd vergen.
- In de meeste gevallen is een externe bibliotheek vereist

Verschillen server en client side
cookies zijn server side en hebben een maximum opslag van 4kb
local storage is client side en heeft een maximum opslag van 5mb, daarnaast zal local storage langer online blijven.

Na het lezen van deze artikelen is voor mij helemaal duidelijk wat het precieze verschil is tussen serverside en clientside renderen. Dit zal mij veel helpen bij het vak Progressive Web Apps.

#### Interessante Bronnen

- [FreeCodeCamp](https://www.freecodecamp.org/news/what-exactly-is-client-side-rendering-and-hows-it-different-from-server-side-rendering-bd5c786b340d/)
- [Developers](https://www.toptal.com/front-end/client-side-vs-server-side-pre-rendering)
- [Medium](https://medium.com/@benjburkholder/javascript-seo-server-side-rendering-vs-client-side-rendering-bc06b8ca2383)
