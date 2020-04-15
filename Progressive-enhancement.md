# Progressive enhancement
Progressive enhancement is wanneer een pagina is opgebouwd in lagen. Van HTML naar CSS naar Javascript. Dit zodat wanneer bijvoorbeeld het Javascript van de pagina wegvalt niet direct de hele website niet meer werkt maar alsnog werkt door HTML en CSS. Ook moet de website werken door alleen HTML. Dit zodat de pagina te zien is voor iemand met traag wifi.

Als dit correct is uitgevoerd is jouw pagina progressive enhanced

### Code voorbeeld

#### html
Stel je maakt een form met een image input. In plain html codeer je het als volgt:
``` 
<form>
     <label for="img">Profielfoto</label>
      <input type="file" id="img"  accept="image/*" onchange="ziebestand()">
      <img src="img/user.png" alt="afbeelding voorbeeld">
<form>
```
![html foto](https://github.com/kilroy763/fe-assessment-2/blob/master/img/Screenshot%202020-04-15%20at%2011.08.48.png)

Dit toont een simpel input blokje met ervoor de label en erachter het gekozen bestand. Dit is duidelijk en te gebruiken. Er achter is er een afbeelding te zien van een statisch icoon.

#### css

in css maak je het hele formulier mooi en style je de volledige pagina. Je geeft de image een grootte mee en maakt het input veld mooier.

#### Javascript