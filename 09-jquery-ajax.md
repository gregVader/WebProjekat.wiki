# 9 JQuery / AJAX

Globalna promenljiva: **$**

```javascript
$(document).ready(function(){
    ...
})
```

- Selekcija elemenata

```javascript
let imeEl = $('#ime');
let ime = imeEl.val();
```

`'#ime'` - može da bude bilo koji css selektor

`imeEl` - jQuery wrapper objekat DOM stabla

- Selekcija pomoću atributa

```javascript
let imeEl = $("input[name=ime]");
```

- Događaji

```javascript
$("div").click(function() { $(".red").hide(); });
$("form").submit(function(event) { event.preventDefault(); ... })
```

- Manipulisanje DOM stablom

```javascript
//dodavanje deteta
$("td")[1].append("Unesite ime");

//promena css stilova
$("p").css("color", "red");
```

## AJAX

Asynchronous JavaScript and XML

- razmena podataka je asinhrona
- razmena podataka je tipično u formatu JSON (JavaScript Object Notation)

### GET metoda

```javascript
$.get("/user", //link, putanja
      function(data, status){ // callback funkcija
        ...
      }
);
```

### POST metoda

```javascript
$.post("/user", //link, putanja
       {
           ime: "Pera",
           prezime: "Peric"
       },
       function(data, status){
           ...
       }
);
```

`data` - podaci sa servera

`status` - status kod HTTP odgovora

## Serijalizacija i deserijalizacija

Java klasa `ObjectMapper`

- Slanje objekata sa servera

```java
protected void doGet(ServletRequest request, ServletResponse response){
    ...
    String usersJson = mapper.writeValueAsString(users);
    response.setContentType("application/json");
    response.setStatus(200);
    response.getWriter().print(usersJson);
}
```

```javascript
function(data, status){
    let users = JSON.parse(data);
    ...
}
```

- Slanje objekta na server

```java
protected void doPost(ServletRequest request, ServletResponse response){
    String payload = request.getReader();
    User user = mapper.readValue(payload, User.class);
    ...
}
```