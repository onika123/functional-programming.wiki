# ID Survey opschonen

Eerst alle data oproepen
```
//stop alle data in een string
//plaats de data in de html file
const surveyAnswers = data;
console.log("Survey anwers are;", surveyAnswers)
```

Vervolgens alle antwoorden van 1 variabele oproepen
```
let koffieThee = []
let koffieData
let theeData
let koffieTheeData
for (answer of surveyAnswers) {
    koffieThee.push(answer.theeOfKoffie)
}

console.log(koffieThee)
```
Nagaan hoeveel participanten er alleen koffie of thee drinken, of een van beide, of allebei met een functie 
```
//functie voor koffie en thee opschonen
function dataOpschonenKoffieThee() {

    //antwoorden met alleen koffie
    koffieData = koffieThee.filter(entry => entry === "Koffie");
    //hoeveel participanten drinken alleen koffie
    console.log("Aantal participanten die alleen koffie drinken:", koffieData.length)

    //antwoorden met alleen thee
    theeData = koffieThee.filter(entry => entry === "Thee");
    //hoeveel participanten drinken alleen thee
    console.log("Aantal participanten die alleen thee drinken:",theeData.length)

    //antwoorden met beide
    koffieTheeData = koffieThee.filter(entry => entry === "Thee. Koffie")
    //hoeveel participanten drinken beide
    console.log("Aantal participanten die beide drinken:",koffieTheeData.length)
    
    //antwoorden met geen van beide
    geenVanBeideData = koffieThee.filter(entry => entry === "Geen van beiden")
    //hoeveel participanten drinken zowel geen thee als koffie
    console.log("Aantal participanten die zowel geen koffie als thee drinken:", geenVanBeideData.length)

};

//functie uitvoeren
dataOpschonenKoffieThee()

```
Uitkomst in de console:
```
Aantal participanten die alleen koffie drinken: 37
Aantal participanten die alleen thee drinken: 27
Aantal participanten die beide drinken: 20
Aantal participanten die zowel geen koffie als thee drinken: 9


```

Nu gaan we data opschonen:

```
//lijst met antwoorden van oogkleur aanroepen
let oogKleur = []
let oogkleurData
for (answer of surveyAnswers) {
    oogKleur.push(answer.oogKleur)
}
```

De antwoorden van oogkleur ben ik gaan opschonen met een functie:

```

```
```
```
```
```
```
```
```