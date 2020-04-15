# Scope

Javascript heeft 2 soorten van een scope. Een local en global Scope. Het verschil is de locatie waar we de variabelen kunnen gebruiken in de code.

## Global Scope
Een Global scope wordt gedefinieerd buiten een functie en kan dus overal gebruik worden.
Bijvoorbeeld:
```
var merk = Suzuki;

function auto() {
      return merk;
}

console.log(auto());
```
merk kan overal oproepen worden maar omdat merk voor de functie wordt meegegeven en in de functie wordt teruggegeven aan de functie kan die ook via de functie worden meegegeven.

## Local Scope
Een Local scope wordt gedefinieerd in een functie en kan dus alleen daar gebruikt worden.
Bijvoorbeeld:
```
function auto() {
      var merk = Suzuki;
      return merk;
}

console.log(auto());
```
Dit geeft ook Suzuki mee omdat de variabele een naam krijgt in de functie maar voor de return. Als de variabele na de return pas wordt aangemaakt werkt het niet. Ook werkt console.log(merk) niet omdat die in de functie staat.


mmtuts. (2018). 16: JavaScript Scopes | Local Scope and Global Scope in JavaScript | JavaScript Tutorial | mmtuts [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=hTU1OSbnov8 op 2 april 2020