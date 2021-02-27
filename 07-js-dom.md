# 7 JavaScript - DOM

- Skripting jezik sa podrškom za OOP
- Netipizirani, slabo struktuirani jezik
- Interpretira se u browseru
- Read-evaluate-loop konzola u browseru (REPL)

- Deklaracija promenljivih

```javascript
var a = 5;
let a = 5; // vidljiva samo u svom programskom bloku
```

- Funkcije

```javascript
function add(a, b) {
    return a + b;
}
```

- Objekti

```javascript
let proizvod = {
    ime: "TV",
    cena: 500.0,
    stanje: 2
}
```

- Nizovi

```javascript
let niz = ["1", 2, 0.4, null, {name: "Pera"}];
```

- For petlja

```javascript
for(let elem of niz){
    ...
}

for(let key in niz){
    let elem = niz[key];
    ...
}

for(let key in proizvod){
    console.log(proizvod[key]);
}
// console> TV, 500.0, 2
```

- if

```javascript
if(uslov){
    ...
} else if(drugiUslov) {
    ...
} else {
    ...
}
```

- falsey values: `false`, `0`, `""`, `null`, `undefined`, `NaN`

- truthy values: sve što nije falsey

- ugrađeni objekti u browseru:
  - document
  - window
  - location
  - history

- provera jednakosti

```javascript
2 == "2"    //true
2 === "2"   //false
```

- Funkcije prvog reda

```javascript
function doStuff(callback) {
    ...
    let cb = callback;
    cb();
    ...
}
```

```javascript
function returnFn() {
    return function(a, b) {
        return a + b;
    }
}
```

```javascript
function returnFn(c){
    return function(a,b){
        return a + b + c;
    }
}

let fn = returnFn(3);
fn(1, 2);   // = 6
```

## Document Object Model (DOM)

- Pristup elementima
  - `document.getElementById`
  - `document.getElementsByName`
  - `document.getElementsByClassname`
  - `document.getElementsByTagName`
  - ...
- Atributi DOM objekata

```javascript
let imeEl = document.getElementsByName('ime')[0];
let ime = imeEl.value;
imeEl.style.background = 'red';
```

- Događaji

```html
<button onclick="funkcija()">Klikni</button>
```

- Event bubbling

```html
<html>
    <head>
        <script>
            function forma(e) { e.stopPropagation(); alert('forma'); }
            function input(e) { e.stopPropagation(); alert('input'); }
        </script>
    </head>
    <body>
        <form oninput="forma(event)">
            <table>
                <input onclick="input(event)">
            </table>
        </form>
    </body>
</html>
```

- Kreiranje DOM elementa

```javascript
function load(event){
    let tableData = document.createElement('td');
    tableData.appendChild(document.createTextNode('neki sadrzaj'));
}

window.onload = load;
```

## Povezivanje javascript fajlova sa html stranicom

- Javascript kod u stranici

```html
<script>
    //programski kod
</script>
```

- Posebna javascript datoteka

```html
<script src="putanja/do/fajla.js"></script>
```

Putanja može da bude relativna, apsolutna ili neka adresa sa drugog servera.
