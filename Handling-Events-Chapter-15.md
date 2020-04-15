https://eloquentjavascript.net/15_event.html

# Event handlers
Een event handler voer je uit door in Javascript een addEventListener toe te passen. Hierdoor luistert javascript naar een eventlistener die jij uitkiest op een bepaalde knop of toets. Als je "click" toepast dan luistert die wanneer er geklikt wordt en zodra dat gedaan wordt voert die de code die erna beschreven staat uit.

# Events and DOM nodes
Je kan een event ook specifiek op een DOM element zetten. bijvoorbeeld button.addEventListener("click"). Dit zorgt ervoor dat als er op de button geklikt wordt er een bepaalde code wordt uitgevoerd. De Eventlistener is nu specifiek op de button en niks anders. Je kan wel oneindig vaak klikken.
button.addEventListener("click", once) staat toe dat er maar 1 keer geklikt wordt

# Event objects
Je kan ook zien met de muis welk deel van de muis is gebruikt om te klikken. Dat doe je als volgt:
```
<button>Click me any way you want</button>
<script>
  let button = document.querySelector("button");
  button.addEventListener("mousedown", event => {
    if (event.button == 0) {
      console.log("Left button");
    } else if (event.button == 1) {
      console.log("Middle button");
    } else if (event.button == 2) {
      console.log("Right button");
    }
  });
</script>
```
# Propagation
Als een handler op een button zit in een p dan betekent dat dat de handler effect heeft op de P en op de Button. Om dit tegen te gaan heb je propagation. Je kan op een element de event. stopPropagation oproepen wanneer een specifieke knop is ingedrukt en dan gebeurt dit niet.
Alle objects hebben ook een target. Hierdoor kan je direct inzien of je de correcte node hebt.

# Default actions
preventDefault zorgt ervoor dat normale acties niet doorgaan. Een normale actie is bijvoorbeeld het scrollen door pijltje naar beneden of het selectie menu als je rechter muisknop indrukt.

# Key events
Wanneer een toets ingedrukt is vuurt de browser een KeyDown event af en wanneer de toets losgelaten wordt een KeyUp. Zodra de toets ingedrukt blijft refresht het KeyDown event steeds.

# Pointer events
Je hebt 2 manieren voor interactie met een scherm. Een muis of touchscreen.

# Mouse clicks
De muis heeft hetzelfde als een toets. Het heeft een MouseDown en een MouseUp event. Het muisevent valt op het element waarop de muis wordt ingedrukt en wordt losgelaten. Als dit op 2 verschillende elementen wordt gedaan heb je er dus meerdere. Er is ook spraken van een DBClick als er 2 keer achter elkaar gedrukt wordt.

# Touch events
Als je op je scherm drukt krijg je gelijke events als de mouse clicks. De touchstart is vergelijkbaar met mousedown, touchend met mousup en touchmove met mousemove.

# Scroll events
Door scroll events kan je gemakkelijk een progressiebar maken voor de gebruiker omdat je in kan zien hoever die scrolt.

# Focus events
Het focus event zorgt ervoor dat er gefocused wordt op 1 element en zodra die klaar is wordt het een blur event. Dit helpt de gebruiker met bijvoorbeeld het invullen van een form

# Load event
Het load event wordt gevuurd als de pagina klaar is met laden. Hierdoor kan je sommige elementen specifiek pas afvuren als de pagina klaar is met laden.

# Events and the event loop
Je hebt workers die op hun eigen tijd naast het main script hun ding uitvoeren. Dit zodat het main script door kan gaan op eigen tempo en de workers zijn werk kan doen. Dit zodat er geen errors ontstaan door bijvoorbeeld async functies

# Timers
er zijn 2 soorten timers. De setTimeout, dit zorgt er voor dat een functie start na een x aantal milliseconden en een setInterval. Dit reset telkens in van een x aantal milliseconden

# Debouncing
Debouncing is wanneer je een setTimeout op een event zet omdat dat bepaalde event meerdere malen achter elkaar afgevuurd kan worden wat je niet wilt omdat de website dan kan vastlopen.