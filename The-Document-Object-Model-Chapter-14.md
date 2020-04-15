https://eloquentjavascript.net/14_dom.html

# Document structure
In een html is alles genest in blokken. 
in de body zit een main die een section heeft met daarin een p. Dit zit allemaal in elkaar als blokjes maar die P kan het section blokje delen met bijvoorbeeld een A of button. Hier kan je Javascript aan binden.

# Trees
De tree laat zien hoe alles genest is. Dit is bijvoorbeeld wanneer je een html bestand hebt wat uittakt naar 2 blokken, een Head en Body. In de head zit een title en in de body weer 2 blokken wat sections zijn. Zo takt alles zich uit als een boom en is alles overzichtelijk. De bladeren hiervan zijn de teksten die bijvoorbeeld in een P staat.

# The standard
Door dat er verschillende standaarden zijn, zijn er verschillende talen. Je hebt 2 soorten nodes, een text en element variant. een element node is een titel in een h1 en een text node is simpelweg text zonder iets eromheen.

# Moving through the tree
Je kan je gemakkelijk door de tree bewegen. Je kan je door de tree bewegen door parent en child nodes. Javascript geeft je de optie om er meer te gebruiken. Het firstChild en lastChild element wijzen naar de eerste of laatste child element van het geselecteerde element. De next of previous Sibling geeft je het volgende of vorige element in hetzelfde DOM hierachie. Hiermee kan je makkelijk met Javascript door een tree heen bewegen.

# Finding elements
Wil je direct een element pakken en niet lastig door de tree heen bewegen. Dan is er getElementsByTagName(")[]. Hiermee kan je een TagName selecteren en die direct aanpassen. In de blokhaakjes doe je een getal die refereert naar de hoeveelste tag in het HTML element je wilt verwijzen. 2 andere opties zijn via  een ID of een Class. Dan gebruik je getElementByID of getElementByClassName

# Changing the document
Je kan het document veranderen via Javascript. Dit kan door bijvoorbeeld appendChild. Hiermee voeg je een childelement toe aan het element. replaceChild laat je 2 elementen met elkaar vervangen.

# Creating nodes
createTextNode geeft ons text node dat we in het document kunnen plaatsen en op het scherm kunnen tonen. Hierdoor kan je bijvoorbeeld een alt text van een foto tonen in plaats van de foto.

# Attributes
Als je een attribuut zelf wilt maken kan je hem maken met setAttribute. 
Door getAttribute kan je het attribuut controleren.

# Layout
Een text blok of kop is een block element. Een A of een strong element zijn inline elements.
offsetWidth of offsetHeight geeft je de hoogte of breedte wat een element inneemt in pixels van een block element.
clientWidth of clientHeight geeft je de hoogte of breedte wat een inline element inneemt zonder de border ervan.
getBoundingClientRect geeft je direct alle properties van een element. het aantal pixels boven, onder, links en rechts.

# Styling
Er zijn verschillende style tags. Bijv een strong of een a die een blauwe kleur heeft. De blauwe kleur kan je veranderen door style="color: green". Dit is alleen geen correcte manier en je kan het beter toepassen in een los css bestand.

# Cascading styles
In Cascading Style Sheets ofterwel CSS kan je verschillende elementen van je HTML aanpassen. Je kan ze een andere kleur geven of groter maken maar kan ze ook een hele lijn in laten nemen of juist 2 elementen naast elkaar zetten.

# Query selectors
De querySelectorAll kan je teruggeven hoevaak een tag voorkomt in html. Stel je vraagt  
```   
return document.querySelectorAll(selector).length;``` en je doet ```console.log(count("p")); ```Krijg je het aantal p tags terug van de console. Je hebt ook querySelector. Die is specifiek voor 1 element.
