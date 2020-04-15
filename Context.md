# Context

Wanneer een method in een object staat. Pakt 'this' alles mee van dat object en logt dat.
Bijvoorbeeld:
```
const video = {
      title : 'a',
      play() {
            console.log(this)
     }
};

video.stop = function() {
      console.log(this)
}

video.stop
```
Ondanks dat video.stop wordt aangeroepen neemt die alsnog de elementen mee van const video omdat die onderdeel uitmaken van het video object.
Als dit gedaan wordt in een function dan pakt het this element de window object erbij.

Programming with Mosh. (2018). JavaScript this Keyword [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=gvicrj31JOM Op 25 maart 2020
