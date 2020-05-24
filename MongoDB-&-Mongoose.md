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

Het maken van records (samen met updates, verwijderingen en query's) zijn asynchrone bewerkingen - je maakt een callback aan die wordt aangeroepen wanneer de bewerking is voltooid. De API gebruikt het eerste argument voor de callback en dat is altijd een foutwaarde (of null). Als de API een resultaat oplevert, wordt dit resultaat als het tweede argument gegeven.

Je kunt create () ook gebruiken om de modelinstantie te definiëren terwijl u deze opslaat. De callback retourneert een fout voor het eerste argument en de nieuw gemaakte modelinstantie voor het tweede argument.

```js
SomeModel.create({ name: 'also_awesome' }, function (err, awesome_instance) {
  if (err) return handleError(err);
  // saved!
});
```
Elk model heeft een bijbehorende verbinding (dit is de standaardverbinding wanneer je mongoose.model () gebruikt). Je maakt een nieuwe verbinding en roept .model () erop aan om de documenten in een andere database te maken.

Je kunt de velden in een nieuw record openen met de puntsyntax en de waarde wijzigen. Om de gewijzigde waarde op te slaan in de database gebruik je save () of update()

```js
// Access model field values using dot notation
console.log(awesome_instance.name); //should log 'also_awesome'

// Change record by modifying the fields, then calling save().
awesome_instance.name="New cool name";
awesome_instance.save(function (err) {
   if (err) return handleError(err); // saved!
});
```
##### Searching for records
Je kunt records opzoeken door de querymethoden, je geeft de queryvoorwaarden op als een JSON-document. Hieronder kun je zien hoe je alle atleten in een database kunt vinden die tennis spelen, alleen de naam en leeftijd van de atleet worden teruggegeven. 

```js
var Athlete = mongoose.model('Athlete', yourSchema);

// find all athletes who play tennis, selecting the 'name' and 'age' fields
Athlete.find({ 'sport': 'Tennis' }, 'name age', function (err, athletes) {
  if (err) return handleError(err);
  // 'athletes' contains the list of athletes that match the criteria.
})
```
Zodra je geen callback opgeeft, geeft de API een variabele van het type Query terug. Je kunt dit query-object gebruiken om een query op te bouwen en deze vervolgens (met een callback) later uit te voeren met de methode exec().

```js
// find all athletes that play tennis
var query = Athlete.find({ 'sport': 'Tennis' });

// selecting the 'name' and 'age' fields
query.select('name age');

// limit our results to 5 items
query.limit(5);

// sort by age
query.sort({ age: -1 });

// execute the query at a later time
query.exec(function (err, athletes) {
  if (err) return handleError(err);
  // athletes contains an ordered list of 5 athletes who play Tennis
})
```


De find () -methode haalt alle overeenkomende records op, maar vaak wilt je maar één match. De volgende methodenquery voor één record:

* findById (): Vindt het document met de opgegeven id (elk document heeft een unieke id).
* findOne (): Zoekt een enkel document dat voldoet aan de opgegeven criteria.
* findByIdAndRemove (), findByIdAndUpdate (), findOneAndRemove (), findOneAndUpdate (): zoekt een enkel document op id of criteria en werkt het bij of verwijdert het. Dit zijn handige gemaksfuncties voor het bijwerken en verwijderen van records.

##### Working with related documents — population
Het is mogelijk verwijzingen te maken van het ene document naar het andere door middel van ObjectId-Schemafield. Het veld slaat de id van het gerelateerde model op. Als je de inhoud van het bijbehorende document nodig hebt, kun je de methode populate() in een query gebruiken om de id te vervangen door de gegevens.

Dit schema defineert auteurs en verhalen. Elke auteur kan meerdere verhalen hebben, die we vertegenwoordigen als een reeks Objectid. Elk verhaal kan 1 auteur hebben. De "ref" vertelt het schema welk model er aan het veld kan worden toegewezen. 

```js
var mongoose = require('mongoose')
  , Schema = mongoose.Schema

var authorSchema = Schema({
  name    : String,
  stories : [{ type: Schema.Types.ObjectId, ref: 'Story' }]
});

var storySchema = Schema({
  author : { type: Schema.Types.ObjectId, ref: 'Author' },
  title    : String
});

var Story  = mongoose.model('Story', storySchema);
var Author = mongoose.model('Author', authorSchema);
```

Door de waarde een id te geven kunnen we de verwijzingen opslaan. 

```js
var bob = new Author({ name: 'Bob Smith' });

bob.save(function (err) {
  if (err) return handleError(err);

  //Bob now exists, so lets create a story
  var story = new Story({
    title: "Bob goes sledding",
    author: bob._id    // assign the _id from the our author Bob. This ID is created by default!
  });

  story.save(function (err) {
    if (err) return handleError(err);
    // Bob now has his story
  });
});
```

Om de auteurinformatie in de verhaalresultaten te krijgen gebruiken we populate ().

```js
Story
.findOne({ title: 'Bob goes sledding' })
.populate('author') //This populates the author id with actual author information!
.exec(function (err, story) {
  if (err) return handleError(err);
  console.log('The author is %s', story.author.name);
  // prints "The author is Bob Smith"
});
```

##### One schema/model per file
Je kunt schema's en modellen maken met elke gewenste bestandsstructuur, maar het is aan te raden om elk modelschema in zijn eigen module te definiëren en vervolgens de methode te exporteren om het model te maken.

```js
// File: ./models/somemodel.js

//Require Mongoose
var mongoose = require('mongoose');

//Define a schema
var Schema = mongoose.Schema;

var SomeModelSchema = new Schema({
  a_string          : String,
  a_date            : Date,
});

//Export function to create "SomeModel" model class
module.exports = mongoose.model('SomeModel', SomeModelSchema );
```
Je kunt het model direct in andere bestanden opvragen en gebruiken.

```js
//Create a SomeModel model just by requiring the module
var SomeModel = require('../models/somemodel')

// Use the SomeModel object (model) to find all SomeModel records
SomeModel.find(callback_function);
```

#### Setting up the MongoDB database
Als eerste gaan we een MongoDB-database opzetten die we kunnen gebruiken om de bibliotheekgegevens op te slaan. Hiervoor gaan de MongoDB Atlat gratis cloud-gehoste sandbox-database gebruiken. Deze databaselaag is niet geschikt voor productiewebsites omdat het geen redundantie heeft, maar wel handig voor ontwikkeling en prototyping. 

1. Klik op "Build a cluster" in de overview
<img width="633" alt="1" src="https://user-images.githubusercontent.com/45422060/82750653-ce0dbb00-9db1-11ea-8bf4-556f3791ffd5.png">

2. Hiermee wordt het scherm Nieuw cluster maken geopend.
<img width="635" alt="2" src="https://user-images.githubusercontent.com/45422060/82750657-d108ab80-9db1-11ea-9ea7-24ce875b544f.png"> <br>
* Kies een cloudprovider wanneer u MongoDB Atlas gebruikt.
* Selecteer een provider in het gedeelte Cloudprovider en regio. Verschillende providers bieden verschillende regio's aan.
* Selecteer een regio die is gemarkeerd als "GRATIS TIER BESCHIKBAAR".
* Klik op de knop "create Cluster" (het maken van het cluster duurt enkele minuten).

3. Je komt terug op het overzicht van de clusters
<img width="634" alt="3" src="https://user-images.githubusercontent.com/45422060/82750659-d239d880-9db1-11ea-9519-4e20d1752966.png"> <br>
Klik op de button "Collections"

4. Hierdoor worden de collections geopend
<img width="634" alt="4" src="https://user-images.githubusercontent.com/45422060/82750661-d2d26f00-9db1-11ea-9ea0-eda90a1fde08.png"> <br>
Klik op de "Add My Own Data" button.

5. Hierdoor wordt het scherm geopend om een database aan te maken
<img width="421" alt="5" src="https://user-images.githubusercontent.com/45422060/82750662-d2d26f00-9db1-11ea-83c2-463f10ced584.png"> <br>

* Voer de naam voor de nieuwe database in als "local_library".
* Voer de naam van de collectie in als "Collectie0".
* Klik op de button "Create" om de database aan te maken

6. Je komt terug op de collection pagina, maar nu is de database aangemaakt
<img width="637" alt="6" src="https://user-images.githubusercontent.com/45422060/82750663-d36b0580-9db1-11ea-9927-f323ec8d77ac.png"> <br>
Klik op de overview tab

7. Klik op de "Connect" button
<img width="637" alt="7" src="https://user-images.githubusercontent.com/45422060/82750664-d4039c00-9db1-11ea-9b62-e1278ab1d703.png"> <br>

8. Hierdoor wordt het scherm: "Connect to cluster" geopend
<img width="635" alt="8" src="https://user-images.githubusercontent.com/45422060/82750666-d4039c00-9db1-11ea-861f-54303b2bc1e5.png"> <br>

* Klik op de knop "Add a new IP-adress", voer 0.0.0.0/0 in voor het IP-adres en klik op de knop "Add IP-adres".
Opmerking: het is een goede gewoonte om de IP-adressen te beperken die verbinding kunnen maken met uw database en andere bronnen. Hier staan ​​we overal een verbinding toe omdat we niet weten waar het verzoek na implementatie vandaan komt.

* Voer een gebruikersnaam en wachtwoord in en klik op de knop "Create MongoDB-user".
Opmerking: gebruik geen speciale tekens in uw MongoDB-gebruikerswachtwoord, omdat mangoest de verbindingsreeks mogelijk niet correct ontleedt.

* Als je de 2 voorgaande stappen hebt voltooid, wordt de knop "Choose a connection method" groen.
* Klik op de knop "Choose a connection method".

9. Je zou nu de "Choose connection" tab moeten kunnen aanklikken
<img width="637" alt="9" src="https://user-images.githubusercontent.com/45422060/82750667-d49c3280-9db1-11ea-9c65-902db0b83383.png"> <br>
Klik op "Connect your application"

10.
<img width="635" alt="10" src="https://user-images.githubusercontent.com/45422060/82750668-d49c3280-9db1-11ea-9746-960305ff8e22.png"> <br>

* Klik op de knop "Copy" om de verbindingsreeks te kopiëren.
* Bewaar deze string ergens veilig.
* Werk het wachtwoord bij met het wachtwoord van uw gebruiker.
* Vervang de test door **local_library**.

De database is aangemaakt en heeft een URL (met gebruikersnaam en wachtwoord) die je kunt gebruiken om er toegang tot te krijgen. Dit ziet er ongeveer zo uit:
> mongodb+srv://your_user_name:your_password@cluster0-mbdj7.mongodb.net/local_library?retryWrites=true

#### Install Mongoose
> npm install mongoose

#### Connect to MongoDB
Voeg de volgende code toe aan de root van app.js

```js
//Set up mongoose connection
var mongoose = require('mongoose');
var mongoDB = 'insert_your_database_url_here';
mongoose.connect(mongoDB, { useNewUrlParser: true });
var db = mongoose.connection;
db.on('error', console.error.bind(console, 'MongoDB connection error:'));
```

#### Defining the LocalLibrary Schema
Voor elk model gaan we een aparte module definiëren. Als eerste maken we map voor alle modellen in de projectroot (/models) en maak daarna voor iedere module een bestand aan:

```js
/express-locallibrary-tutorial  //the project root
  /models
    author.js
    book.js
    bookinstance.js
    genre.js
```

##### Author model
```js 
var mongoose = require('mongoose');

var Schema = mongoose.Schema;

var AuthorSchema = new Schema(
  {
    first_name: {type: String, required: true, max: 100},
    family_name: {type: String, required: true, max: 100},
    date_of_birth: {type: Date},
    date_of_death: {type: Date},
  }
);

// Virtual for author's full name
AuthorSchema
.virtual('name')
.get(function () {

// To avoid errors in cases where an author does not have either a family name or first name
// We want to make sure we handle the exception by returning an empty string for that case

  var fullname = '';
  if (this.first_name && this.family_name) {
    fullname = this.family_name + ', ' + this.first_name
  }
  if (!this.first_name || !this.family_name) {
    fullname = '';
  }

  return fullname;
});

// Virtual for author's lifespan
AuthorSchema
.virtual('lifespan')
.get(function () {
  return (this.date_of_death.getYear() - this.date_of_birth.getYear()).toString();
});

// Virtual for author's URL
AuthorSchema
.virtual('url')
.get(function () {
  return '/catalog/author/' + this._id;
});

//Export model
module.exports = mongoose.model('Author', AuthorSchema);
```

##### Book model
```js
var mongoose = require('mongoose');

var Schema = mongoose.Schema;

var BookSchema = new Schema(
  {
    title: {type: String, required: true},
    author: {type: Schema.Types.ObjectId, ref: 'Author', required: true},
    summary: {type: String, required: true},
    isbn: {type: String, required: true},
    genre: [{type: Schema.Types.ObjectId, ref: 'Genre'}]
  }
);

// Virtual for book's URL
BookSchema
.virtual('url')
.get(function () {
  return '/catalog/book/' + this._id;
});

//Export model
module.exports = mongoose.model('Book', BookSchema);
```

##### BookInstance Model
```js
var mongoose = require('mongoose');

var Schema = mongoose.Schema;

var BookInstanceSchema = new Schema(
  {
    book: { type: Schema.Types.ObjectId, ref: 'Book', required: true }, //reference to the associated book
    imprint: {type: String, required: true},
    status: {type: String, required: true, enum: ['Available', 'Maintenance', 'Loaned', 'Reserved'], default: 'Maintenance'},
    due_back: {type: Date, default: Date.now}
  }
);

// Virtual for bookinstance's URL
BookInstanceSchema
.virtual('url')
.get(function () {
  return '/catalog/bookinstance/' + this._id;
});

//Export model
module.exports = mongoose.model('BookInstance', BookInstanceSchema);
```

#### Testing
Om te testen of alles goed werkt, voeren we een onafhankelijk script uit om items van elk type te maken:

1. Download het bestand populatedb.js in je express-locallibrary-tutorial-directory (op hetzelfde niveau als package.json)
**Sidenote:** Je hoeft niet te weten hoe dit bestand werkt, het voegt voorbeeldgegevens toe aan de database

2. Voer het volgende commando uit om de asynchrone module te installeren. Deze is nodig voor het script
> npm install async

3. Voeg tussen de haakjes jouw eigen mongodb url in en voer het commando uit

> node populatedb <your mongodb url>

5. Het script moet doorlopen tot aan de voltooiing en items weergeven zoals deze in de terminal worden gemaakt.

Als eerste moet een een account aanmaken op [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register). 
#### Interessante bronnnen
* [Free Code Camp](https://www.freecodecamp.org/learn/)
* [MDN Using a Database](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/mongoose)
* [Mongoose Guide](https://mongoosejs.com/docs/guide.html)
* [Database Intergration Express](https://expressjs.com/en/guide/database-integration.html)




