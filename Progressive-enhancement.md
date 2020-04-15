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

Dat ziet er ls volgt uit:
![html voorbeeld](https://github.com/kilroy763/fe-assessment-2/blob/master/img/Screenshot%202020-04-15%20at%2011.08.48.png)

Dit toont een simpel input blokje met ervoor de label en erachter het gekozen bestand. Dit is duidelijk en te gebruiken. Er achter is er een afbeelding te zien van een statisch icoon.

#### css

in css maak je het hele formulier mooi en style je de volledige pagina. Je geeft de image een grootte mee en maakt het input veld mooier.

Dat ziet er als volgt uit
![voorbeeld css](https://github.com/kilroy763/fe-assessment-2/blob/master/img/Screenshot%202020-04-15%20at%2011.12.28.png)

#### Javascript
Met Javascript voeg je een element toe die niet van belang is maar het wel gebruiksvriendelijker maakt. Met javascript gebruik je de volgende code de afbeelding te tonen zodat de gebruiker weet welke afbeelding hij gekozen heeft. 
``` 
function ziebestand() {                                                                         
  voorbeeld = document.querySelector('img');        
  bestand = document.querySelector('input[type=file]').files[0];
  lezer = new FileReader();

  lezer.onloadend = function () {
    voorbeeld.src = lezer.result;
  }
  lezer.readAsDataURL(bestand);

  var lezer;
  var bestand;
  var voorbeeld;
  var foto = lezer.result
}
``` 
Dat ziet er als volgt uit:
![voorbeeld javascript](https://github.com/kilroy763/fe-assessment-2/blob/master/img/Screenshot%202020-04-15%20at%2011.15.35.png)


## Samengevat
Door het gebruik van progressive enhancement heb je een mooi image veld voor je form. De html is er om de input tag te tonen. De css om het mooi te maken en de Javascript om de afbeelding te tonen. Ondanks je wilt dat iedereen het zo ziet is dat niet altijd het geval alleen omdat progressive enhancement is toegepast hoef je je daar geen zorgen om te maken. De gebruiker kan ook zonder javascript perfect een afbeelding invoeren en zelfs zonder css is het mogelijk!