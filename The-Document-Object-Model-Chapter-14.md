https://eloquentjavascript.net/14_dom.html

# Document structure
In een html is alles genest in blokken. 
in de body zit een main die een section heeft met daarin een p. Dit zit allemaal in elkaar als blokjes maar die P kan het section blokje delen met bijvoorbeeld een A of button. Hier kan je Javascript aan binden.

# Trees
De tree laat zien hoe alles genest is. Dit is bijvoorbeeld wanneer je een html bestand hebt wat uittakt naar 2 blokken, een Head en Body. In de head zit een title en in de body weer 2 blokken wat sections zijn. Zo takt alles zich uit als een boom en is alles overzichtelijk. De bladeren hiervan zijn de teksten die bijvoorbeeld in een P staat.

# The standard
Door dat er verschillende standaarden zijn, zijn er verschillende talen. Je hebt 2 soorten nodes, een text en element variant. een element node is een titel in een h1 en een text node is simpelweg text zonder iets eromheen.

# Moving through the tree
Je kan je gemakkelijk door de tree bewegen. Je kan je door de tree bewegen door parent en child nodes. Javascript geeft je de optie om er meer te gebruiken. Het firstChild en 