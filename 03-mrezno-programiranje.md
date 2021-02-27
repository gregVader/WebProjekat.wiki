# 3 Mrežno programiranje

Klijent-server

*Protokoli*: serijalizovani bajtovi na mrežu, tekstualni ili binarni sadržaj u programu

Komunikacija preko **socketa** - TCP konekcija

Port - integer (0-65535)

## Socket i ServerSocket

> Client.java

```java
Socket sock = null;
try{
    InetAddress addr = InetAddress.getByName("127.0.0.1"); //localhost
    int port = 9000;
    sock = new Socket(addr, port);

    String poruka = "Hello";

    PrintWriter writer = new PrintWriter(new OutputStreamWriter(sock.getOutputStream()), true);
    writer.println(poruka);

    BufferedReader reader = new BufferedReader(new InputStreamReader(sock.getInputStream()));
    String odgovor = reader.readLine();

    System.out.println("Server " + odgovor);
}catch(Exception e){
    e.printStackTrace();
}finally{
    sock.close();
}
```

> Server.java

```java
int port = 9000;
ServerSocket ss = null;
try{
    System.out.println("Server is listening on port: " + port);
    ss = new ServerSocket(port);

    while(true){
        Socket sock = ss.accept();

        BufferedReader reader = new BufferedReader(new InputStreamReader(sock.getInputStream()));
        String zahtev = reader.readLine();
        System.put.println("Server received request " + zahtev);

        PrintWriter writer = new PrintWriter(new OutputStreamWriter(sock.getOutputStream()), true);
        writer.println("Server says: " + zahtev);

        sock.close();
    }
} catch(Exception e){
    e.printStackTrace();
} finally{
    ss.close();
}
```

## Konkurentno programiranje

```java
public class ServerThread extends Thread {
    private Socket sock;

    public ServerThread(Socket sock){
        this.sock = sock;
    }

    @Override
    public void run(){
        try{
            BufferedReader reader = new BufferedReader(new InputStreamReader(sock.getInputStream()));
            String zahtev = reader.readLine();
            System.put.println("Server received request " + zahtev);

            PrintWriter writer = new PrintWriter(new OutputStreamWriter(sock.getOutputStream()), true);
            writer.println("Server says: " + zahtev);
            sock.close();
        } catch(Exception e){
            e.printStackTrace();
        }
    }
}
```

> Server.java

```java
int port = 9000;
ServerSocket ss = null;
try{
    System.out.println("Server is listening on port: " + port);
    ss = new ServerSocket(port);

    while(true){
        Socket sock = ss.accept();

        // instanciramo serverski thread
        ServerThread thread = new ServerThread(sock);
        thread.start();
    }
} catch(Exception e){
    e.printStackTrace();
} finally{
    ss.close();
}
```