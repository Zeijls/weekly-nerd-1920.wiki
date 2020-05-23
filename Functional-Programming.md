### Functional Programming

#### Inleiding

Na het afronden van de laatste vakken van deze minor kreeg ik de feedback dat ik mij nu moet gaan richten op het refactoren van de code. Kleinere en DRY functies, functional programming. We hebben het hier al vaker over gehad tijdens de lessen, maar toen ging het dwars langs mij heen omdat ik nog te druk bezig was met het begrijpen van de code zelf.

Tijdens de meesterproef wil ik hiermee aan de slag, maar het leek mij een goede voorbereiding om hier alvast wat research naar te doen en een artikel over te schrijven.

Functional programming is een stijl voor het bouwen van de structuur van je code.

##### Pure functies

Een functie is puur zodra het aan de volgende eisen voldoet:

###### Het geeft hetzelfde resultaat als het dezelfde argumenten mee krijgt.

Stel je voor dat we een functie willen implementeren die de oppervlakte van een cirkel berekent. Een onzuivere functie krijgt straal als parameter en berekent vervolgens straal _ straal _ PI. In Clojure komt de operator op de eerste plaats, dus radius _ radius _ PI wordt (\* radius radius PI):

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

###### Bestanden Lezen
Als de functie externe bestanden kan lezen is het geen pure functie, omdat de content kan veranderen.

###### Random number generator
Elke functie die afhankelijk is van een random nummer kan niet puur zijn. 

###### Het veroorzaakt geen waarneembare bijwerkingen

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

**Observatie:  ** Het veranderen van waardes binnen een functie wordt ontmoedigt binnen Functional Programming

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


###### Voordelen pure functies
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

###### Immutability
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

###### Referentiële transparantie


#### Interessante Bronnen

- [Medium](https://medium.com/the-renaissance-developer/functional-programming-40dfe049461e)