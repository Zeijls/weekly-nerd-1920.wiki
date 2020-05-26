### Functional Programming

#### Inleiding

Na het afronden van de laatste vakken van deze minor kreeg ik de feedback dat ik mij nu moet gaan richten op het refactoren van de code. Kleinere en DRY functies, functional programming. We hebben het hier al vaker over gehad tijdens de lessen, maar toen ging het dwars langs mij heen omdat ik nog te druk bezig was met het begrijpen van de code zelf.

Tijdens de meesterproef wil ik hiermee aan de slag, maar het leek mij een goede voorbereiding om hier alvast wat research naar te doen en een artikel over te schrijven.

Functional programming is een stijl voor het bouwen van de structuur van je code.

#### Pure functies

Een functie is puur zodra het aan de volgende eisen voldoet:

###### Het geeft hetzelfde resultaat als het dezelfde argumenten mee krijgt.

Stel je voor dat we een functie willen implementeren die de oppervlakte van een cirkel berekent. Een onzuivere functie krijgt straal als parameter en berekent vervolgens straal _ straal _ PI. In [Clojure](https://clojure.org/) komt de operator op de eerste plaats, dus radius _ radius _ PI wordt (\* radius radius PI):

```js
(def PI 3.14)

(defn calculate-area
  [radius]
  (* radius radius PI))

(calculate-area 10) ;; returns 314.0
```

Stel je voor dat sommige wiskundigen ontdekken dat de PI-waarde eigenlijk 42 is.
Onze onzuivere functie resulteert nu in 10 _ 10 _ 42 = 4200. Voor dezelfde parameter (radius = 10) hebben we een ander resultaat.

```js
(def PI 3.14)

(defn calculate-area
  [radius, PI]
  (* radius radius PI))

(calculate-area 10 PI) ;; returns 314.0
```

Nu geven we altijd de PI-waarde door als parameter aan de functie. Dus nu hebben we alleen toegang tot parameters die aan de functie zijn doorgegeven. Geen extern object.

- Voor de parameters radius = 10 & PI = 3,14 hebben we altijd hetzelfde resultaat: 314,0
- Voor de parameters radius = 10 & PI = 42 hebben we altijd hetzelfde resultaat: 4200

#### Bestanden Lezen
Als de functie externe bestanden kan lezen is het geen pure functie, omdat de content kan veranderen.

#### Random number generator
Elke functie die afhankelijk is van een random nummer kan niet puur zijn. 

#### Het veroorzaakt geen waarneembare bijwerkingen

Nu willen we een functie implementeren om een ​​geheel getal te ontvangen en de waarde te verhogen met 1.

```js

(def counter 1)

(defn increase-counter
  [value]
  (def counter (inc value))) ;; please don't do this

(increase-counter counter) ;; 2
counter ;; 2

```

De counter waarde wordt met deze inpure functie ontvangen en verhoogd de waarde met 1.

**Observatie:** Het veranderen van waardes binnen een functie wordt ontmoedigt binnen Functional Programming

Nu wordt de functie in het globale object aangepast, maar hoe los je dit op binnen de scope. 

```js

(def counter 1)

(defn increase-counter
  [value]
  (inc value))

(increase-counter counter) ;; 2
counter ;; 1
```
De counter waarde geeft 2 terug, maar de tellerwaarde is nog steeds hetzelfde. De functie geeft de verhoogde waarde terug zonder hier de waarde van zijn variabele voor te wijzigen. 

Met de bovenstaande regels is iedere functie geisoleerd, en kan hij geen invloed uitoefenen op andere delen van het systeem. Pure functies zijn stabiel, consistent en voorspelbaar. Met dezelfde parameters geven de functies altijd hetzelfde resultaat. 


#### Voordelen pure functies
Het is makkelijk om pure functies te testen met verschillende contexten. 
* Gegeven een parameter A → verwacht dat de functie waarde B retourneert
* Gegeven een parameter C → verwacht dat de functie waarde D retourneert
Een eenvoudig voorbeeld is een functie om een ​​verzameling getallen te ontvangen en te verwachten dat deze elk element van deze verzameling verhoogt.

```js
(defn increment-numbers
  [numbers]
  (map inc numbers))
```

We ontvangen de nummerverzameling en gebruiken kaart met inc-functie om elk nummer te verhogen en een nieuwe lijst met opgehoogde nummers te retourneren.

```js

(= [2 3 4 5 6] (increment-numbers [1 2 3 4 5])) ;; true
```

Voor de input [1 2 3 4 5] zou de verwachte output [2 3 4 5 6] zijn.

#### Immutability
> Unchanging over time or unable to be changed.

Als je data niet kunt veranderen, kan de status niet veranderen nadat ze zijn aangemaakt. **Als je een object wil veranderen wat immutable is, kan dat niet.** In plaats daarvan kan je een nieuw object met de nieuwe waarde creëren.
In Javascript gebruiken we meestal de for-loop. 

```js

var values = [1, 2, 3, 4, 5];
var sumOfValues = 0;

for (var i = 0; i < values.length; i++) {
  sumOfValues += values[i];
}

sumOfValues // 15
```

Voor elke iteratie veranderen we de status i en sumOfValue.

```js
(defn sum
  [values]
  (loop [vals values
         total 0]
    (if (empty? vals)
      total
      (recur (rest vals) (+ (first vals) total)))))

(sum [1 2 3 4 5]) ;; 15
```

Hierboven staat een somfunctie die een vector met numerieke waardes ontvangt. De herhaling blijft doorlopen in de loop totdat de vector leeg is (Recursion base case). Voor elke iteratie tellen we 1 bij de waarde op van de totale accumulator. Door de recursie houden we de variabelen immutable. 

Het is ook heel gebruikelijk om de final state van een object op te bouwen. Stel we hebben een string en willen deze string omzetten in een "url slug". 

In OOP Ruby maken we een class aan, UrlSlugify. En deze klas zal heeft een slugify methode om de string input om te zetten in een urlslug. 

```js
class UrlSlugify
  attr_reader :text
  
  def initialize(text)
    @text = text
  end

  def slugify!
    text.downcase!
    text.strip!
    text.gsub!(' ', '-')
  end
end

UrlSlugify.new(' I will be a url slug   ').slugify! # "i-will-be-a-url-slug"
```
In deze functie staat een verplichte programmering die precies zegt wat we willen doen in elk slugify-proces:
1. lower-case: Kleine letters 
2. trim: Verwijder nutteloze witte spaties 
3. replace: Vervang de witte ruimte door een koppelteken

Het resultaat van deze functie wordt gebruikt voor de invoer van de volgende functie, zonder dat de oorspronkelijke invoerreeks wordt gewijzigd. 

```js

(defn slugify
  [string]
  (clojure.string/replace
    (clojure.string/lower-case
      (clojure.string/trim string)) #" " "-"))

(slugify " I will be a url slug   ")
```

We combineren alle 3 functies en we kunnen onze string "slugify". In het combineren van functies, kunnen we de comp-functie gebruiken om alle 3 de functies samen te stellen:

```js
(defn slugify
  [string]
  ((comp #(clojure.string/replace % #" " "-")
         clojure.string/lower-case
         clojure.string/trim)
    string))

(slugify " I will be a url slug   ") ;; "i-will-be-a-url-slug"
```
Een andere oplossing is om de threading-macro te gebruiken. In principe kunnen we functies samenstellen met de "->" operator.

```js

(defn slugify
  [string]
  (-> string
      (clojure.string/trim)
      (clojure.string/lower-case)
      (clojure.string/replace #" " "-")))

(slugify " I will be a url slug   ") ;; "i-will-be-a-url-slug"
```

De operator -> neemt de string en geeft deze door aan de trimfunctie. En dan wordt het resultaat doorgegeven aan de functie voor kleine letters. En tot slot wordt het resultaat doorgegeven aan de vervangingsfunctie.

#### Referentiële transparantie

Het idee van functies als eersteklas entiteiten is dat functies ook als waarden worden behandeld en als gegevens worden gebruikt.
In Clojure is het gebruikelijk om defn te gebruiken om functies te definiëren, maar dit is slechts syntactische suiker voor (def foo (fn ...)). fn retourneert de functie zelf. defn retourneert een var die naar een functieobject verwijst.
Functioneert als eersteklas entiteiten kunnen:
- Verwijzen vanuit constanten en variabelen
- Doorgeven als een parameter aan andere functies
- Retourneren als een resultaat van andere functies
Het idee om functies als waarden te behandelen, en functies als data door te geven. Op deze manier kunnen we functies combineren met andere functies om nieuwe functies te creëren met nieuw gedrag.
Stel je voor dat we een functie hebben die twee waarden optelt en dan de waarde verdubbelt. Iets zoals dit:

```js
(defn double-sum
  [a b]
  (* 2 (+ a b)))
```

Nu een functie die waarden aftrekt en het dubbele retourneert:
```js
(defn double-subtraction
  [a b]
  (* 2 (- a b)))
```

Deze functies hebben een vergelijkbare logica, maar het verschil is de operatorfuncties. Als we functies als waarden kunnen behandelen en als argumenten doorgeven, kunnen we een functie bouwen die de operatorfunctie ontvangt en deze binnen onze functie gebruiken. 

```js
(defn double-operator
  [f a b]
  (* 2 (f a b)))

(double-operator + 3 1) ;; 8
(double-operator - 3 1) ;; 4
```

Nu hebben we een f-argument en gebruiken het om a en b te verwerken. We hebben de + en - functies doorgegeven om te componeren met de dubbele-operatorfunctie en een nieuw gedrag te creëren.

#### Higher order functions

Wanneer we het hebben over functies van hogere orde, bedoelen we een functie die ofwel:
* Een of meer functies als argumenten heeft
* Of retourneert een functie als resultaat
De dubbele-operatorfunctie die we hierboven hebben geïmplementeerd, is een functie van hogere orde, omdat er een operatorfunctie als argument voor nodig is en deze wordt gebruikt.

Higher order functies kun je ontwikkelen met behulp van filter, map & reduce.

##### Filter
Er is een verzameling die we willen filteren op een attribuut. De filterfunctie geeft true of false terug. Als de callback-expressie waar is, zal de filterfunctie de onderstaande code uitvoeren. Als de expressie niet waar is doet hij niets.

```js 
var filterArray = function(x, coll) {
  var resultArray = [];

  for (var i = 0; i < coll.length; i++) {
    if (coll[i] < x) {
      resultArray.push(coll[i]);
    }
  }

  return resultArray;
}

console.log(filterArray(3, [10, 9, 8, 2, 7, 5, 1, 3, 0])); // (3) [2, 1, 0]
```

##### Map
Met behulp van de Map kun je data transformeren. 

> The map method transforms a collection by applying a function to all of its elements and building a new collection from the returned values.

Het hele idee is om een ​​bepaalde collectie om te zetten in een nieuwe collectie.

```js
var values = [1, 2, 3, -4, 5];

for (var i = 0; i < values.length; i++) {
  values[i] = Math.abs(values[i]);
}

console.log(values); // [1, 2, 3, 4, 5]
```

##### Reduce

Het idee van reduce is om een ​​functie en een verzameling te ontvangen en geeft een waarde terug die is gecreëerd door de items te combineren.
Een veelvoorkomend voorbeeld waar mensen over praten is om het totale bedrag van een bestelling te krijgen. Stel je voor dat je op amazon.com was en voegt product 1, 2, 3 en 4 toe aan het winkelwagentje (bestelling). Nu willen we het totale bedrag van de winkelwagen berekenen.
Op een dwingende manier zouden we de bestellijst herhalen en elk productbedrag optellen tot het totale bedrag.

```js

var orders = [
  { productTitle: "Product 1", amount: 10 },
  { productTitle: "Product 2", amount: 30 },
  { productTitle: "Product 3", amount: 20 },
  { productTitle: "Product 4", amount: 60 }
];

var totalAmount = 0;

for (var i = 0; i < orders.length; i++) {
  totalAmount += orders[i].amount;
}

console.log(totalAmount); // 120
```

#### Interessante Bronnen

* [Functional Programming](https://medium.com/the-renaissance-developer/functional-programming-40dfe049461e)
* [What is FP?](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0)
* [Learning FB with JS](https://www.youtube.com/watch?v=e-5obm1G_FY)
* [Functional-light-programming](https://medium.com/@vincentkempers_/functional-light-programming-helped-me-a-lot-99856a9ac0ff)
* [Clojure](https://clojure.org/)