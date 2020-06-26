# Progressive enhancement
Wanneer de wifi slecht is is het handig om een slechtere versie van de pagina te laten zien. Hierdoor kan alle content altijd worden laten zien. Ook geld dit voor andere browsers, waar misschien grid niet word ondersteund. Je kan bijvoorbeeld CSS zichzelf laten overwriten, dus eerst iets flex-box geven en later overwriten met grid. Zo hebben browsers die geen grid ondersteunen flex. Let ook op de JS van je site. Soms laad deze niet in, en dan moet wel alle(of belangrijke) content nog te zien zijn.
## Job stories
### General job story
> Wanneer ik een contactformulier aan het invullen ben wil ik weten wanneer ik iets verkeerd heb ingevuld, waardoor ik snel dat kan aanpassen.    

### JS job story
> Wanneer ik een contactformulier aan het invullen ben wil ik op een niet storende manier zien wanneer ik iets verkeerd of goed heb ingevuld, ook wanneer ik toch op de verzendknop druk, zodat ik makkelijk iets kan aanpassen of rustig verder kan gaan.    

### CSS job story
> Wanneer ik een veld in het contactformulier verkeerd heb ingevuld wil ik dat weten, zodat ik de fout kan herstellen en het formulier goed kan invullen.    

### HTML job story
> Wanneer ik een contactformulier invul wil ik makkelijk kunnen zijn wat ik waar moet invullen, zodat ik zo min mogelijk fouten kan maken tijdens het invullen.    

## Toepassing
Het formulier is duidelijk gestructureerd in de HTML en wordt vervolgens gestyled voor CSS. Wanneer de javaScript niet in word geladen is de HTML & CSS genoeg om een mooi formulier te laten zien, maar dan optbreken er een paar interacties. Wanneer de JS wel beschikbaar is staat er bijvoorbeeld een character count en word het duidelijker wanneer je een afbeelding hebt geüpload, daarbij krijg je ook een pop-up wanneer je iets verkeerd hebt ingevuld maar toch op de verstuur knop drukt.
 
# DOM & Recursion
De dom is de structuur van een html document. Door middel van javaScript kun je door de DOM heen navigeren en er dingen uit pakken. Soms wil je meerdere dingen uit de DOM halen. Om deze eruit te halen moet je een recursive function maken. Dit is een functie die zichzelf herhaalt tot hij alles door is. Zo kun je dus bijvoorbeeld alle p elementen of articles uit de DOM halen. Een recursion function kan met een loop, maar gaat vaak moet een function die lijkt op een loop omdat je daar meer complexe systemen mee kan doen.

# Scope
Binnen een javascript bestand heb je verschillende functies en variabelen. Ook heb je verschillende scopes binnen een javascript bestand, deze hebben invloed op je variabelen en je moet ermee rekening houden wanneer je een variabele aanmaakt. 
```javascript
var car;    
var age = 21;    
var hobby = 'programming'    
```

De globale scope zijn bijvoorbeeld variabelen die over het hele document zichtbaar zijn (zoals hierboven) . Vaak staan deze bovenaan een document gedeclareerd, en je kan ze vanuit elke positie in het javascript document aanroepen, omdat ze globaal zijn. Zo kunnen functies later in het document gebruik maken van de variabele age.
```javascript
function myFunction() {    
var a = 2;    
var b = 3+a;    
}    
```

Ook heb je in javascript een local scope. Dit is wanneer je bijvoorbeeld een variabele declareert binnen een functie. In het bovenstaande voorbeeld staan variabelen a en b binnen de functie, en staan dus in een local scope. A en b kun je daarom later niet oproepen in het document, ze zijn dus niet zichtbaar buiten de functie.    

```javascript
var age = 4;    
function messageAge() {    
var name = d0cument.querySelector(".name");    
console.log("de leeftijd van " + name + " is " + age + " jaar");    
}    
messageAge()  //'de leeftijd van |name| is 4 jaar'    
```
Door global scope en local scope te mixen heb je onderscheid tussen de belangrijke variabelen die het hele document nodig heeft, en kleine variabelen die je nodig hebt in alleen een functie. In het voorbeeld hierboven is age dus een belangrijk element en de name is alleen nodig in de functie. Hierdoor wordt de code lichter om te runnen aangezien de variabele name alleen bestaat binnen de functie.

# Context
```javascript
const movie = {    
   script: 'a',    
   lines: ["a", "b", "c"],    
   show() {    
      console.log(this);    
  }    
};    
    
movie.show //Dit logt het object van waar show() in zit in de console    
```
Context is de plek waarin je iets zet bij je javascript. Je kan de context achterhalen door 'this' te gebruiken. Als je 'this' aanroept in de console van je browser krijg je 'window' terug, omdat window een globale property is van je browser. Context is vooral belangrijk wanneer je gaat werken met functies in functies, of wanneer je een functie in een object stopt. Wanneer je this gebruikt in een method geeft het het object terug waarin de functie wordt aangeroepen, wat er dus ook hierboven gebeurd. (Programming with Mosh, 2018, 00:00–01:35)

# Closure
Elke scope heeft toegang tot alles buiten zijn eigen scope. Zo is dus de functie zelf een scope maar ook het hele JavaScript bestand is een scope. Dus de functie heeft toegang tot de variabelen die hoger staan dan zijn eigen scope. Dit principe kan ook toegepast worden bij een functie binnen een functie.

```javascript
function oceanFunc() {
  var place = 'Oceaan';
  function logOcean() {
    alert(place);
  }
  return logOcean;
}

var myFunc = oceanFunc();
myFunc();
```

Doordat de functie uit zijn scope alle informatie kan halen kan de code gewoon worden uitgevoerd.    
    
Kortom, wanneer je een functie declareert binnen een andere functie, heeft de binnenste functie toegang tot alle variabelen en scopes van de buitenste functie. Zelfs als de buitenste functie al klaar is met uitvoeren en de variabelen niet meer beschikbaar zijn buiten die functie. (Web Dev Simplifier, 2019, 06:22–06:55)

# Hoisting
```javascript
<p id="paragraph"></p>    
x = 5;    
element = document.getElementById("paragraph");    
element.innerHTML = x;    
var x; 
```   

Hoisting is wanneer je een variabele eerst een waarde geeft voordat deze word gedeclareerd, zoals in bovenstaand voorbeeld. Eerst krijgt x de waarde 5 en later wordt x pas gedeclareerd. In de HTML staat een lege paragraph, met een id die in het javascript bestand word aangeroepen. Bij bovenstaand voorbeeld staat er nu dus in de paragraph een 5. Dit word via javascript hoisting gedaan, omdat de x later pas wordt gedeclareerd. Belangrijk is dat je alleen kan hoisten met het var keyword, en dus niet met let en const.    
> "Basically, it gives us an advantage that no matter where functions and variables are declared, they are moved to the top of their scope regardless of whether their scope is global or local." (Pandey, 2020)

# Bronnen
Pandey, S. (2020, 8 januari). JavaScript | Hoisting. GeeksforGeeks. https://www.geeksforgeeks.org/javascript-hoisting/    
Programming with Mosh. (2018, 15 mei). JavaScript this Keyword [Video]. YouTube. https://www.youtube.com/watch?v=gvicrj31JOM    
Web Dev Simplifier. (2019, 3 december). Learn Closures In 7 Minutes [Video]. YouTube. https://www.youtube.com/watch?v=3a0I8ICR1Vg    
Valutis, O. (2020, 12 mei). Styling & Customizing File Inputs the Smart Way. Codrops. https://tympanus.net/codrops/2015/09/15/styling-customizing-file-inputs-smart-way/    
