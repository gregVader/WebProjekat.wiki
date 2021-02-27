# 5 Servleti

- Komponente koje se izvršavaju u kontekstu web servera i proširuju njegove funkcionalnosti
- Koriste se (između ostalog) za generisanje **dinamičkih datoteka**
- Implementiraju se kao Java klase koje nasleđuju apstraktnu klasu `HttpServlet`

```java
@WebServlet("/TestServlet")
public class TestServlet extends HttpServlet {
    
    public void init(ServletConfig config) throws ServletException {
        ...
    }

    protected doGet(HttpServlet request, HttpServlet response) throws ServletException, IOException {
        ...
        // parametar 'name' iz url-a
        String ime = request.getParameter("name");
    }

    protected doPost(HttpServlet request, HttpServlet response) throws ServletException, IOException {
        ...
        // parametar 'name' iz tela zahteva
        String ime = request.getParameter("name");
    }
}
```

- Servlet mapping (URL mapping) - `/TestServlet`

## Kreiranje dinamičkih web projekata u Eclipse-u

1. Eclipse > Help > Install new software
2. Install `Web, XML, Java EE and OSGi Enterprise Development` package
3. Restart Eclipse
4. Change perspective to JavaEE
5. File > New > Dynamic Web Project
6. Next, Next, Generate web.xml deployment descriptor
7. Project Explorer > WebContent > WEB-INF > web.xml

Konfiguracioni fajl `web.xml` gde se može podesiti glavna stranica servera.

8. Java Resources > src > mojpaket

Kreirati novu Servlet klasu

### Podešavanje servera u projektu

1. Left click on project > Properties > Targeted Runtimes > New...
2. Apache > Apache Tomcat vX.X > Next > Browse server directory > Finish

### Pokretanje aplikacije

- Iz fajl sistema

1. Podešavanje porta:

> Fajl `putanja-do-tomcat-foldera/conf/server.xml`

```xml
<Connector port="8080" protocol="HTTP/1.1"
        ... />
```

2. Pokretanje servera - Windows

Pokretati fajl `putanja-do-tomcat-foldera/bin/startup.bat`

2. Pokretanje servera - Linux

U konzoli ukucati `sh catalina.sh run` - (pokretati `catalina.sh` skriptu)

- Iz Eclipse okruženja

1. Left click on project > Run as.. > Run on Server

Aplikacija je dostupna na linku `localhost:8080/ImeProjekta`
