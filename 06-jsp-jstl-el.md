# 6 JSP/JSTL/EL

## Java Servlet Pages

- Izrazi 

```jsp
<%=user.getFirstName()%>
```

- Skripleti

```jsp
<%for(User user : users) {%>
```

- Deklaracije

```jsp
<%!User user = new User("Pera", "Peric");%>
```

- Direktive

```jsp
<%@ page contentType="text/plain" %>
```

Tomcat automatski generiše servlet sa sadržajem jsp stranice.

## Java beans

- Obične Java klase
- Prazan konstruktor, privatna polja, getteri i setteri

## Opseg vidljivosti

1. **Page** - vidljivo na jsp stranici
2. **Request** - vidljivo na jsp stranici i bilo kome koji je poslao zahtev

```java
protected void doPost(ServletRequest request, ServletResponse response){
    ...
    request.setAttribute("err", "Invalid username / password");
    doGet(request, response);
}
```

3. **Session** - vidljivo korisniku za vreme svog rada

```java
protected void doPost(ServletRequest request, ServletResponse response){
    ...
    User user = userDao.find(username, password);
    ...
    // sesija je povezan sa cookie-jem
    HttpSession session = request.getSession();
    // dodavanje korisnika u sesiju
    session.setAttribute("user", user);
    // čitanje korisnika iz sesije
    User user = (User) session.getAttribute("user");
}
```

4. **Application** - vidljivo svim članovima aplikacije (deljeni resurs)

```java
public void init(){
    super.init();
    ServletContext ctx = getServletContext();
    // dodavanje objekta u servletski kontekst
    ctx.setAttribute("users", new UserDAO());
}

protected void doPost(ServletRequest request, ServletResponse response){
    ServletContext ctx = getServletContext();
    // čitanje objekta iz servletskog konteksta
    UserDAO dao = (UserDAO) ctx.getAttribute("users");
}
```

## Redirekcija

- Obično preusmeravanje

```java
protected void doPost(ServletRequest request, ServletResponse response){
    ...
    response.sendRedirect("DrugiServlet");
}
```

Možemo preusmeravanje izvršiti na drugi servlet, na drugu putanju ili stranicu.

- Request dispatcher

```java
protected void doGet(ServletRequest request, ServletResponse response){
    RequestDispatcher disp = request.getRequestDispatcher("/LoginServlet");
    disp.forward(request, response);
}
```

Sa request dispatcherom možemo preusmeriti korisnika bez da on bude svestan preusmeravanja.

### Preusmeravanje na JSP stranicu

```java
RequestDispatcher disp = request.getRequestDispatcher("/JSP/products.jsp");
disp.forward(request, response);
```

## Kreiranje JSP stranice

Direktive

```jsp
<%@page import="beans.Product" %>
<%@page contentType="text/html; charset=UTF-8" %>
```

Java beans

```jsp
<jsp:useBean id="products" class="dao.ProductDAO" scope="application"/>
<jsp:useBean id="user" class="beans.User" scope="session"/>
```

Izrazi

```jsp
<h1>Welcome, <%=user.getFirstName() %></h1>
<table>
    <tbody>
        <% for(Product p: products.findAll()) { %>
            <tr>
                <td><%= p.getName() %></td>
            </tr>
        <% } %>
    </tbody>
</table>
```

## MVC šablon

- Model: Java Beans
- View: JSP
- Controller: Servlet

## Expression Language (EL)

```jsp
<% for(Product p: products.findAll()) { %>
    <tr>
        <td>${p.name}</td>
    </tr>
<% } %>
```

Expression Language će pokušati da pronađe promenljivu `p` po opsezima vidljivost. Dakle prvo će pokušati da pronađe na stranici (što je ovde i slučaj), ali ako je ne nađe tražiće u request opsegu, pa u session opsegu i u application opsegu.

## JSP Standard Tag Library (JSTL)

### Kako se koristi:

- `jstl.jar` i `standard.jar` ubaciti u {projekat}/WEB-INF/lib
- Dodati u JSP stranicu direktivu:

```jsp
<%@ taglib prefix="c", uri="http://java.sun.com/jsp/jstl/core" %>
```

### JSTL tagovi

- if

```jsp
<c:if test="${not empty lista}">
    ...
</c:if>
```

- switch

```jsp
<c:choose>
    <c:when test="${condition1}">
        ...
    </c:when>
    <c:when test="${condition2}">
        ...
    </c:when>
    <c:otherwise>
        ...
    </c:otherwise>
</c:choose>
```

- for

```jsp
<c:forEach var="item" items="${products.findAll()}">
    ...
</c:forEach>
```