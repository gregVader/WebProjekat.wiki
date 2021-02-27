# 8 JavaScript Prototype

## Kreiranje objekata

- JSON

```javascript
var person = {
    firstName: "John",
    lastName: "Doe",
    age: 50
}
```

- Object

```javascript
var person = new Object();
person.firstName = "John";
person.lastName = "Doe";
person.age = 50;
```

- Konstruktor

```javascript
function Person(firstName, lastName, age) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
};

var person = new Person("John", "Doe", 50);
```

### Metode

```javascript
function Korisnik(ime, prezime, lozinka){
    this.ime = ime;
    this.prezime = prezime;
    this.lozinka = lozinka;
    // metoda punoIme()
    this.punoIme = function(){
        return this.ime + " " + this.prezime;
    };
}
```

> Umesto metoda u objektima, preferiraju se metode dodate u prototip određene klase.

## Prototipovi

Na vrhu hijerarhije prototipova se nalazi `Object.prototype`

Polja koja se kače na `prototype` ponašaju se kao **statička** polja u Javi - svi objekti jedne klase (prototipa) imaju istu referencu na njih

```javascript
Korisnik.prototype.punoIme = function() {
    return this.ime + " " + this.prezime
}
```

## Nasleđivanje

```javascript
function MaloprodajniKorisnik(ime, prezime, lozinka) {
    Korisnik.call(this, ime, prezime, lozinka);
};

// kako bi prototip MaloprodajniKorisnik nasleđivao metode prototipa Korisnik:
MaloprodajniKorisnik.prototype = Object.create(Korisnik.prototype);

// eksplicitno se definiše koji je konstruktor
MaloprodajniKorisnik.prototype.constructor = MaloprodajniKorisnik;
```

### Redefinisanje metode

```javascript
MaloprodajniKorisnik.prototype.punoIme = function() {
    return "Maloprodajni korisnik " + Korisnik.prototype.call(this);
}
```