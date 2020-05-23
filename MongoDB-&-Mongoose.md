#### Introductie

Tijdens het vak Real Time Web werd er sterk aangeraden om de data op te slaan in een database. Ik ben hier tijdens dit vak wel aan begonnen, en heb de database ook opgezet. Door tijdnood heb ik uiteindelijk geen data in de database opgeslagen. Tijdens de Meesterproef wil ik met mijn team ook aan de slag met een database, dus het leek me verstandig om mijzelf hier alvast op voor te bereiden. 

Ik heb hier een tutorial over gevonden op [Free Code Camp](https://www.freecodecamp.org/learn/). Deze wil ik gaan volgen en ik zal mijn ervaringen delen. 

#### Introduction to the MongoDB and Mongoose Challenges

MongoDB is een database die gegevensrecords (documenten) opslaat voor gebruik door een applicatie. Mongo is een niet-relationele "NoSQL" -database. Dit betekent dat Mongo alle bijbehorende gegevens opslaat in één record, in plaats van het op te slaan in veel vooraf ingestelde tabellen zoals in een SQL-database. Enkele voordelen van dit opslagmodel zijn:

* Schaalbaarheid: standaard worden niet-relationele databases opgesplitst (of "gedeeld") over veel systemen in plaats van slechts één. Dit maakt het gemakkelijker om de prestaties tegen lagere kosten te verbeteren.
* Flexibiliteit: nieuwe datasets en eigenschappen kunnen aan een document worden toegevoegd zonder dat voor die data een nieuwe tabel hoeft te worden gemaakt.
* Replicatie: kopieën van de database lopen parallel, dus als er een uitvalt, wordt een van de kopieën de nieuwe primaire gegevensbron.
* Hoewel er veel niet-relationele databases zijn, maakt Mongo's gebruik van JSON als documentopslagstructuur het een logische keuze bij het leren van backend JavaScript. Toegang tot documenten en hun eigenschappen is als toegang tot objecten in JavaScript.

Mongoose.js is een npm-module voor Node.js waarmee je objecten voor Mongo kunt schrijven zoals je in JavaScript zou doen. Dit kan het eenvoudiger maken om documenten te maken voor opslag in Mongo.

#### Designing LocalLibrary Model
Voordat je instapt en de modellen begint te coderen, is het de moeite waard om even na te denken over welke gegevens we moeten opslaan en de relaties tussen de verschillende objecten.

We weten dat we informatie over boeken (titel, samenvatting, auteur, genre, ISBN) moeten opslaan en dat we mogelijk meerdere exemplaren beschikbaar hebben (met wereldwijd unieke ID's, beschikbaarheidsstatussen, enz.). Mogelijk moeten we meer informatie over de auteur opslaan dan alleen hun naam, en er kunnen meerdere auteurs zijn met dezelfde of vergelijkbare namen. We willen informatie kunnen sorteren op basis van boektitel, auteur, genre en categorie.

Bij het ontwerpen van uw modellen is het logisch om voor elk "object" (een groep gerelateerde informatie) afzonderlijke modellen te hebben. In dit geval zijn enkele voor de hand liggende kandidaten voor deze modellen boeken, boekinstanties en auteurs.

Mogelijk wilt u ook modellen gebruiken om keuzelijstopties weer te geven (bijv. Zoals een vervolgkeuzelijst met keuzes), in plaats van de keuzes hard te coderen in de website zelf - dit wordt aanbevolen als niet alle opties vooraf bekend zijn of kan veranderen. Een goed voorbeeld is een genre (bijvoorbeeld fantasie, sciencefiction, etc.).

Zodra we onze modellen en velden hebben bepaald, moeten we nadenken over de onderlinge relaties.

Met dat in gedachten, toont het onderstaande UML-associatiediagram de modellen die we in dit geval zullen definiëren (als vakken). Zoals hierboven besproken, hebben we modellen gemaakt voor het boek (de algemene details van het boek), boekinstantie (status van specifieke fysieke kopieën van het boek die beschikbaar zijn in het systeem) en auteur. We hebben ook besloten om een ​​model voor het genre te hebben, zodat waarden dynamisch kunnen worden gecreëerd. We hebben besloten om geen model te hebben voor de BookInstance: status - we zullen de acceptabele waarden hard coderen omdat we niet verwachten dat deze zullen veranderen. In elk van de vakken ziet u de modelnaam, de veldnamen en -typen, en ook de methoden en hun retourtypen.

Het diagram toont ook de relaties tussen de modellen, inclusief hun multipliciteiten. De veelvouden zijn de getallen in het diagram die de getallen (maximum en minimum) van elk model tonen die in de relatie aanwezig kunnen zijn. De verbindingslijn tussen de vakken laat bijvoorbeeld zien dat Boek en een genre gerelateerd zijn. De nummers die dicht bij het boekmodel staan, laten zien dat een genre nul of meer boeken moet hebben (zoveel als je wilt), terwijl de nummers aan de andere kant van de regel naast het genre aangeven dat een boek nul of meer gekoppelde genres kan hebben .

<img width="667" alt="Screenshot 2020-05-23 at 14 13 58" src="https://user-images.githubusercontent.com/45422060/82730417-ba098100-9cff-11ea-960e-22d97669c7b3.png">

#### Mongoose Primer
> Installing mongoose
```js
npm install mongoose
```

> Connecting to mongoose
```js
//Import the mongoose module
var mongoose = require('mongoose');

//Set up default mongoose connection
var mongoDB = 'mongodb://127.0.0.1/my_database';
mongoose.connect(mongoDB, { useNewUrlParser: true });

//Get the default connection
var db = mongoose.connection;

//Bind connection to error event (to get notification of connection errors)
db.on('error', console.error.bind(console, 'MongoDB connection error:'));
```

> Defining and Creating models

Modellen worden gedefinieerd met behulp van de Schema-interface. Met het schema kunt je de velden definiëren die in elk document zijn opgeslagen, samen met hun validatievereisten en standaardwaarden. 

Schema's worden vervolgens "gecompileerd" in modellen met behulp van de mongoose.model () - methode. Zodra je een model hebt, kunt je het gebruiken om objecten van het gegeven type te vinden, te maken, bij te werken en te verwijderen.

##### Schema's definiëren
Hieronder kun je zien hoe je een schema kunt definiëren. Eerst heb je require() mongoose nodig en gebruik vervolgens de Schema-constructor om een ​​nieuwe schema-instantie te maken, waarin de verschillende velden erin worden gedefinieerd in de objectparameter van de constructor.

```js
//Require Mongoose
var mongoose = require('mongoose');

//Define a schema
var Schema = mongoose.Schema;

var SomeModelSchema = new Schema({
  a_string: String,
  a_date: Date
});
```

##### Creating a model
Modellen worden gemaakt van schemas door de mongoose.model() methode te gebruiken:
```js
// Define schema
var Schema = mongoose.Schema;

var SomeModelSchema = new Schema({
  a_string: String,
  a_date: Date
});

// Compile model from schema
var SomeModel = mongoose.model('SomeModel', SomeModelSchema );
```

##### Schema types (fields)
Een schema kan een willekeurig aantal velden hebben. Elk vertegenwoordigt een veld in de documenten die zijn opgeslagen in MongoDB. Een voorbeeldschema dat veel van de algemene veldtypen toont en hoe ze worden gedeclareerd, laat ik hieronder zien.

```js
var schema = new Schema(
{
  name: String,
  binary: Buffer,
  living: Boolean,
  updated: { type: Date, default: Date.now() },
  age: { type: Number, min: 18, max: 65, required: true },
  mixed: Schema.Types.Mixed,
  _someId: Schema.Types.ObjectId,
  array: [],
  ofString: [String], // You can also have an array of each of the other types too.
  nested: { stuff: { type: String, lowercase: true, trim: true } }
})
```

> Schema Types
* ObjectId: vertegenwoordigt specifieke instanties van een model in de database. Een boek kan dit bijvoorbeeld gebruiken om het auteurobject te vertegenwoordigen. Deze bevat in feite de unieke ID (_id) voor het opgegeven object. We kunnen de methode populate () gebruiken om de bijbehorende informatie in te halen wanneer dat nodig is.
* Gemengd: een willekeurig schematype.
* []: Een reeks items. U kunt JavaScript-arraybewerkingen uitvoeren op deze modellen (push, pop, unshift, enz.). De bovenstaande voorbeelden tonen een array met objecten zonder een gespecificeerd type en een array met String-objecten, maar u kunt een array met elk type object hebben.

De code toont ook beide manieren om een ​​veld te declareren:

* Veldnaam en type als een sleutel / waarde-paar (d.w.z. zoals gedaan met velden naam, binair en levend).
* Veldnaam gevolgd door een object dat het type definieert en eventuele andere opties voor het veld. Opties omvatten zaken als:
* standaard waarden.
* ingebouwde validators (bijv. max / min-waarden) en aangepaste validatiefuncties.
* Of het veld verplicht is
* Of String-velden automatisch moeten worden ingesteld op kleine letters, hoofdletters of bijgesneden (bijv. {Type: String, kleine letters: true, trim: true})
* Zie SchemaTypes (Mongoose docs) voor meer informatie over opties.

##### Validation
Mongoose biedt ingebouwde en aangepaste validators en synchrone en asynchrone validators. Hiermee kunt u zowel het acceptabele waardenbereik als het foutbericht voor validatiefouten in alle gevallen specificeren.

De ingebouwde validators omvatten:

Alle SchemaTypes hebben de ingebouwde vereiste validator. Dit wordt gebruikt om aan te geven of het veld moet worden ingevuld om een ​​document op te slaan.
* Nummers hebben min en max validatoren.
* Strings hebben:
** enum: specificeert de set toegestane waarden voor het veld.
** match: specificeert een reguliere expressie waaraan de string moet voldoen.
** maxlength en minlength voor de string.
Het onderstaande voorbeeld (enigszins gewijzigd ten opzichte van de Mongoose-documenten) laat zien hoe u enkele validatortypes en foutmeldingen kunt specificeren:

```js
var breakfastSchema = new Schema({
  eggs: {
    type: Number,
    min: [6, 'Too few eggs'],
    max: 12,
    required: [true, 'Why no eggs?']
  },
  drink: {
    type: String,
    enum: ['Coffee', 'Tea', 'Water',]
  }
});
```

##### Virtual Properties

Virtuele eigenschappen zijn documenteigenschappen die je kunt ophalen en instellen, maar die niet worden behouden voor MongoDB. De getters zijn handig voor het opmaken of combineren van velden, terwijl setters handig zijn voor het decomponeren van een enkele waarde in meerdere waarden voor opslag. Het voorbeeld in de documentatie construeert (en deconstrueert) een virtuele naam met volledige naam uit een voor- en achternaam, wat gemakkelijker en overzichtelijker is dan het construeren van een volledige naam telkens wanneer deze in een sjabloon wordt gebruikt.

##### Methods and query helpers
Een schema kan ook instantiemethoden, statische methoden en query-helpers bevatten. De instantie- en statische methoden zijn vergelijkbaar, maar met het duidelijke verschil dat een instantiemethode is gekoppeld aan een bepaald record en toegang heeft tot het huidige object. Met Query-helpers kunt u mongoose's chainable query builder-API uitbreiden (u kunt bijvoorbeeld een query "byName" toevoegen naast de methoden find (), findOne () en findById ()).

#### Using models
Als je eenmaal een schema hebt gemaakt, kun je het gebruiken om modellen te maken. Het model vertegenwoordigt een verzameling documenten in de database die je kunt doorzoeken, terwijl de instanties van het model individuele documenten vertegenwoordigen die je kunt opslaan en ophalen.

Hieronder een kort overzicht. [Modellen (Mongoose-documenten)](https://mongoosejs.com/docs/models.html).

##### Creating and modifying documents
Om een ​​record te maken, kunt u een exemplaar van het model definiëren en vervolgens save() aanroepen. 

```js
// Create an instance of model SomeModel
var awesome_instance = new SomeModel({ name: 'awesome' });

// Save the new model instance, passing a callback
awesome_instance.save(function (err) {
  if (err) return handleError(err);
  // saved!
});
```




#### Interessante bronnnen
* [Free Code Camp](https://www.freecodecamp.org/learn/)
* [MDN Using a Database](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/mongoose)




