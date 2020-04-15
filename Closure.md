# Closure

een voorbeeld van closure:
```
const myName = "Max"

function printName() {
   console.log(myName)
}

printName()
```
elke scope heeft toegang tot alles buiten zijn scope. Zo is het hele JS bestand een scope maar ook de function. Dus de function heeft toegang tot de const

Dit kan ook met een functie in een functie:
```
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```
Doordat de functie uit zijn scope de informatie kan halen wordt de code gewoon uitgevoerd

Web Dev Simplified. (2019). Learn Closures In 7 Minutes [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=3a0I8ICR1Vg&t=311s Op 12 april 2020

MDN. (2020, 6 maart). Closures. Geraadpleegd op 12 april 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures