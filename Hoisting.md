# Hoisting
```
var dog = "klein"
console.log(dog)
Geeft klein

console.log(dog)
var dog = "klein"
Geeft undefined
```

Javascript ziet het variabele wel omdat het als volgt in zijn werk gaat:
```
var dog 
console.log(dog)
dog = "klein" 

Om dit correct te hoisten moet je het volgende doen
dog = "klein"
console.log(dog)
var dog
nu krijg je wel Klein in de console.
```
Hoisting werkt alleen met var. Niet Let of Const

Steele, C. [Colt S. (2018). WTF Is JavaScript Variable Hoisting [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=j-9_15QBW2s Op 4 april 2020
