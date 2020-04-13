https://eloquentjavascript.net/13_browser.html
# Networks and the Internet
Een netwerk protocol beschrijft een stijl van communiceren over een netwerk. Er zijn netwerk protocols voor het versturen van een email, ontvangen van een email en het delen van bestanden.
Zo heb je HTTP - Hypertext Transfer Protocol. Dat is een protocol voor het ontvangen van genaamde bronnen, bijvoorbeeld een webpagina of fotos.
De meeste protocollen zijn gemaakt op basis andere protocollen. De TCP - Transmission Control Protocol is een protocol dat aantoont wanneer er bestanden niet in de goede orde naar de goede machine gaan. 
Hoe dit gaat is als volgt:
Er is 1 computer dus ontvangt en 1 computer die zend. Die 2 proberen verbinding met elkaar te maken. Zodra dit fout gaat treedt het TCP protocol op.

# The Web
Het web is een stel protocollen en formats dat ons toegang geeft tot het komen op webpagina's. Om hier deel van uit te maken moet je een machine met het internet verbinden en het verbinden met het HTTP protocol op port 80 zodat alle computers de documenten kunnen inzien.
Elk document is genaamd door een URL - Uniform Resource Locator. De URL bestaat uit een
Protocol: http://
Server:   eloquentjavascript.net/
Pad:      13_browser.html

Het eerste deel toont aan welke protocol er gebruikt wordt. Hierbij de HTTP, er is ook een HTTPS variant. Die is veiliger. Dan komt het gedeelte wat de server identificeert en dan het pad wat aangeeft welk document we precies in willen zien.

# HTML
HTML - Hypertext Markup Language is het document formaat dat websites gebruiken. De HTML bevat text wat onderschreden wordt in verschillende "tags" zoals een paragraaf, alinea of kopstukken. HTML bevat een <head> en <body>. In de head staat meestal metadata wat niet te zien is op de website zelf. In de body staat de tekst met eventueel fotos. Hiervoor zijn de <p>, <h1> en <img> tags voor.

# HTML and JavaScript
Om javascript in de html te laden gebruik je een script tag. Dat gebeurt als volgt:
<script src="index.js"></script>
Hierdoor leest de HTML het JavaScript bestand waar verschillende code's in kunnen staan die invloed hebben op de HTMl. Zoals het draaien van een knopje of het tonen van text achter een foto.

# In the sandbox
Het downloaden van programma's op je computer brengt gevaren met zich mee. Het bezoeken van websites niet. Javascript kan niet je bestanden inzien op je computer of rare dingen uitvoeren. De websites bevinden zich in een "sandbox" en kunnen van alles alleen om de "sandbox" heen zit wel een barrière die niet alles toelaat. Het lastige hiermee is dat programma's veel opties moeten hebben maar ook niet teveel.

# Compatibility and the browser wars
Browser wars was het tijdperk dat inter**NET** op gang kwam en er elke keer sprake was van een populaire webbrowser die iedereen gebruikte. Zij voelde zich dan ook als degene die met nieuwe feature's moesten komen. Dit zorgde ervoor dat vele webbrowser fouten opleverde met het laden van de webpagina's. Uiteindelijk kwamen FireFox, Chrome en Safari ook om de hoek kijken en was er niet meer sprake van 1 populaire webbrowser. Hierdoor werd het meer eensgezind en zijn er hedendaags veel minder fouten.