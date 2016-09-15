## Server

### Einstieg 

```csharp

Server server = new Server();
server.start(12345); // port
```

### Nachricht empfangen

```csharp
using System.Net.Sockets;

server.onReceive += new ServerReceiveHandler(
                        (TcpClient client, String type, String message) =>
                        {
                        
                        }
                    );
```

### Nachricht senden
```csharp

server.send(client, type, message); // TcpClient, String, String
server.sendToAll(type, message); // String, String
server.sendToAllExcept(client, type, message); // TcpClient, String, String
```