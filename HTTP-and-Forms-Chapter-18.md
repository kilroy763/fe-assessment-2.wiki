https://eloquentjavascript.net/18_http.html
# The protocol
Een request ziet er als volgt uit:
```
GET /18_http.html HTTP/1.1
Host: eloquentjavascript.net
User-Agent: Your browser's name
```
GET is een method en toont dat we iets willen ontvangen. Je hebt ook delete, post en put.
/18_http.html is het pad 
HTTP/1.1 is de variant van het protocol HTTP

Het antwoord van de server is als volgt:
HTTP/1.1 200 OK
Content-Length: 65585
Content-Type: text/html
Last-Modified: Mon, 08 Jan 2018 10:29:45 GMT

<!doctype html>
... the rest of the document

Het begint met alweer het protocol en de versie. 200 OK betekent dat de site geen errors heeft. Er bestaat ook een 404, dat is een error en een 505. Dat is een fout op de server en niet met het request.
Content-Length is hoe groot het bestand is in bytes
Content-type is in wat voor taal het geschreven is
Last-modified op wat voor datum het voor het laatst bewerkt is
Tot slot wordt de pagina weergegeven.

# Browsers and HTTP
HTML kan een formulier bevatten. Zodra het formulier is ingevuld en verstuurd gebeurt er het volgende
GET /example/message.html?name=Jean&message=Yes%3F HTTP/1.1
De vraagteken toont het einde van de basis url De naam en bericht zijn ingevuld in het form en het & teken wordt gebruikt om de beiden elementen te scheiden.

# Fetch
Fetch geeft een promise terug dat wordt omgezet in een response object waarin het antwoord van de server zit.

# HTTP sandboxing
Dit allemaal laat mensen zich zorgen maken over hun veiligheid. Kunnen sites met elkaar samenwerken? Nee. Een HTTP verzoek kan niet doorgestuurdt worden naar een ander domein.

# Appreciating HTTP
Wanneer je een systeem maakt waarbij het nodig is dat er samenwerking is tussen client side javascript en een programma op de server zijn er verschillende manieren om de samenwerking te bewerkstelligen. Bijvoorbeeld remote procedure calls of door andere HTTP methods te gebruiken.

# Security and HTTPS
Veilige pagina's beginnen met HTTPS in plaats van HTTP. Dit is lastiger in te breken en gegevens te stelen van gebruikers zoals wachtwoorden of emails. Dit omdat HTTPS een uniek verificatie systeem heeft.

# Form fields
Een formulier was er al voor javascript. Dit zodat gebruikers informatie in een HTTP request konden stoppen. Een formulier bestaat uit verschillende input velden, Zoals: text, password, checkbox, radio en file.

# Focus
Je kunt alleen iets intypen in een input veld wanneer er focus op ligt. Dit wordt automatisch door Javascript toegepast door de Focus blur methode.

# Disabled fields
Velden kunnen uitgeschakeld worden door het disabled element. Op disabled velden kan geen focus worden gelegd en kunnen dus niet gebruikt worden

# Text fields
Wanneer er in een text field iets geselecteerd is kan dit gecontroleerd worden door selectionStart en selectionEnd. selectionStart nummert het begin waar de selectie begon is en selectionEnd het laatste geselecteerde stuk.

# Checkboxes and radio buttons
Checkboxes bestaan uit de keuze van 1 optie. Radio buttons 2.

# Select fields
Select velden geven de gebruikers meer opties om uit te kiezen.

# File fields
Een file field kan worden gelezen door javascript en kan aangeven "heb jij dit gekozen...". Het kan wel alleen het bestand lezen en niet de hele computer van de gebruiker.

# Storing data client-side
Een simpele HTML pagina met een beetje javascript kan perfect zijn voor een kleine applicatie. Om dingen te onthouden heb je niks aan Javascript. Dat reset elke keer als de pagina geladen wordt. Hierom moet je localStorage gebruiken. Dit overleeft een refresh van de pagina. Het blijft hangen tot het overschreven wordt.


