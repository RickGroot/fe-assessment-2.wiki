# Progressive enhancement
Wanneer de wifi slecht is is het handig om een slechtere versie van de pagina te laten zien. Hierdoor kan alle content altijd worden laten zien. Ook geld dit voor andere browsers, waar misschien grid niet word ondersteund. Je kan bijvoorbeeld CSS zichzelf laten overwriten, dus eerst iets flex-box geven en later overwriten met grid. Zo hebben browsers die geen grid ondersteunen flex. Let ook op de JS van je site. Soms laad deze niet in, en dan moet wel alle(of belangrijke) content nog te zien zijn.
## Job stories
### Project job story
> Wanneer ik op zoek ben naar leuke personen wil ik kunnen filteren op verschillende categorieën, zodat ik alleen de mensen vind die een eigenschap hebben die ik leuk vindt en de niet leuke interesses/eigenschappen weg worden gelaten.    

### JS job story
> Wanneer ik op ziek ben naar leuke personen wil ik de belangrijkste informatie van personen eerst kunnen zien, zo weet ik snel of ik interesses heb en kan ik meer informatie bekijken.    

### CSS job story
> Wanneer ik aan het zoeken ben wil ik een overzichtelijke lijst van personen hebben, waarin alle informatie staat verwerkt. Hierdoor kan ik snel alle informatie bekijken en leuke personen vinden.    

### HTML job story
> Wanneer ik aan het zoeken ben wil ik alle content van de pagina kunnen zien, zodat ik alsnog alle informatie kan lezen.    

## Toepassing
Alle teksten van de pagina staan in de html. Wanneer alleen de html kan worden ingeladen is dus wel alle content op de pagina beschikbaar, er wordt dus geen content toegevoegd door JS of CSS. Als de CSS wordt ingeladen krijgt alles een mooie style erbij. De classes op de html zijn zo ingesteld dat alle content te zien  is wanneer de JS niet laadt. Hierdoor gaat er dus geen belangrijke content verloren. Wanneer de JS wel wordt geladen werkt het uit klap menu en worden de classes zo aangepast dat de informatie uit klapt. Check een live versie van de pagina hier: https://rickert41-datingsite.glitch.me/list 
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
# Context
Context is de plek waarin je iets zet bij je javascript. Je kan de context achterhalen door 'this' te gebruiken. Als je 'this' aanroept in de console van je browser krijg je 'window' terug, omdat window een globale property is van je browser. Context is vooral belangrijk wanneer je gaat werken met functies in functies, of wanneer je een functie in een object stopt. Wanneer je een functie in een andere functie uitvoert is er een kans dat je undefined terug krijgt wanneer je 'this' aanroept, wat niet de bedoeling is.
# Closure
Als je een functie binnen in een functie aanmaakt, verwacht je dat de variabelen die daar gedeclareerd worden verdwijnen. In onderstaand voorbeeld is de functie isItGone() alleen beschikbaar binnen in de functie myFunc().
```javascript
const myFunc = () => {
  let gone = false;
  const isItGone = () => {
    console.log(gone);
  }
  return isItGone;
}
const createFunc = myFunc();
createFunc();
```
Je zou dus denken dat createFunc() geen false print in de console. Maar dankzij closure in JS doet de code dat dus wel. De functie myFunc() bestond al op het moment dat createFunc() gedeclareerd werd. Hierdoor wordt het een referentie naar de instance isItGone() . En de instance isItGone() wordt op zijn beurt weer een referentie naar zijn lexical environment, de omgeving waar hij in gedeclareerd wordt, in dit geval de functie myFunc() . Dit zorgt ervoor dat de variabele gone blijft bestaan. (Uitleg met behulp van Marvin Sernee)
# Hoisting
```javascript
<p id="paragraph"></p>    
x = 5;    
element = document.getElementById("paragraph");    
element.innerHTML = x;    
var x; 
```   

Hoisting is wanneer je een variabele eerst een waarde geeft voordat deze word gedeclareerd, zoals in bovenstaand voorbeeld. Eerst krijgt x de waarde 5 en later wordt x pas gedeclareerd. In de HTML staat een lege paragraph, met een id die in het javascript bestand word aangeroepen. Bij bovenstaand voorbeeld staat er nu dus in de paragraph een 5. Dit word via javascript hoisting gedaan, omdat de x later pas wordt gedeclareerd. Belangrijk is dat je alleen kan hoisten met het var keyword, en dus niet met let en const.

