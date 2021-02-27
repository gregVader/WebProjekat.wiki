# 4 HTTP protokol

**H**yper **T**ext **T**ransfer **P**rotocol

- klijent-server komunikacija

## HTTP zahtev

```
GET /docs.html HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE 5.01; Windows NT 5.0)
Accept-Cookies: yes
~~ prazan red ~~
```

- HTTP metod: `GET`
- putanja do resursa (URL) - `/docs.html`
- protokol i njegova verzija - `HTTP/1.1`
- dodatne informacije o klijentu u formatu ključ : vrednost

## HTTP odgovor

```
HTTP/1.1 200 OK
Content-Type: text/html

<html>
...
</html>
```

- protokol i njegova verzija: `HTTP/1.1`
- numerički kod odgovora: `200`
- tekstualni opis odgovora: `OK`
- dodatne informacije o serveru u formatu kluč : vrednost (header odgovora)
- sadržaj datoteke-resursa koji se šalje kao odgovor: `<html>...</html>`

## HTTP metode

- GET
- POST
- PUT
- DELETE

## HTTP statusi

- 200 OK
- 404 Not Found
- 500 Internal Server Error
- 403 Forbidden

> [Lista](https://www.restapitutorial.com/httpstatuscodes.html) svih status kodova.

## GET metoda

- parametri

```
GET /search.html?city=Beograd&food=chinese HTTP/1.1
```

## POST metoda

- parametri

```
POST /register HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE 5.01; Windows NT 5.0)

username=pera111&name=Petar&surname=Petrovic
```

## Cookie mehanizam - praćenje sesije

HTTP protokol je **stateless** - svaki par zahtev/odgovor je međusobno nezavistan

- Cookie je jedinstveni identifikator sesije jednog korisnika
- Server u okviru odgovora na zahtev šalje klijentu cookie
- Klijent sačuva cookie i šalje ga prilikom svakog sledećeg zahteva upućenog serveru

![Cookie mehanizam](v04-1.jpg)
