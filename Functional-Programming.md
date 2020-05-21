### Functional Programming

#### Inleiding

Na het afronden van de laatste vakken van deze minor kreeg ik de feedback dat ik mij nu moet gaan richten op het refactoren van de code. Kleinere en DRY functies, functional programming. We hebben het hier al vaker over gehad tijdens de lessen, maar toen ging het dwars langs mij heen omdat ik nog te druk bezig was met het begrijpen.

Tijdens de meesterproef wil ik hiermee aan de slag, maar het leek mij een goede voorbereiding om hier alvast wat research naar te doen en een artikel over te schrijven.

Functional programming is een stijl voor het bouwen van de structuur van je code.

##### Pure functies

Een functie is puur zodra aan deze eisen voldoet:

##### Het geeft hetzelfde resultaat als het dezelfde argumenten mee krijgt.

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

##### Het veroorzaakt geen waarneembare bijwerkingen

Nu willen we een functie implementeren om een ​​geheel getal te ontvangen en de waarde te verhogen met 1.

#### Interessante Bronnen

- [Medium](https://medium.com/the-renaissance-developer/functional-programming-40dfe049461e)