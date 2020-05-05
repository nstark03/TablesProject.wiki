This page will show some sample code for using the library.

Here's about the most basic server side you can write, the waitForConn() method will block, so nothing else can be done in this program.


    import server.Server;
    import java.io.IOException;
    
    public class ServerMain {
    
        public static void main(String[] args) throws IOException {
            Server server = new Server(1234);
            server.waitForConn();
        }
    }

And here's the client:

    import java.io.*;
    import java.util.HashMap;
    
    import client.Client;
    import table.Table;
    import table.TableEntry;
    
    public class ClientMain {
        public static void main(String[] args) throws IOException,ClassNotFoundException {
            Client client = new Client("localhost", 967);

            HashMap<String, Table> map = client.getMap();
            
            Table doubleTable = new Table("double");
            client.addTable(doubleTable);
            
            TableEntry x = new TableEntry("x");
            x.setDoubleValue(15.0);
            TableEntry y = new TableEntry("y");
            y.setDoubleValue(30.0);
            
            client.addEntry(doubleTable, x);
            client.addEntry(doubleTable, y);
            
            client.readMap();
            map = client.getMap();
            
            System.out.println(map.get("double").getEntry("x").getDoubleValue());
            System.out.println(map.get("double").getEntry("y").getDoubleValue());
        }
        
    }

So lets do a quick line-by-line breakdown of the two programs.  The server side is pretty self-explanatory, but...

`
Server server = new Server(1234);
`

Creates a Server object on port 1234, you can use whatever port you want in your program.

`
server.waitForConn();
`

Runs the waiting method, which listens for client connections and creates threads for them.