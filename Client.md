## Client

### Einstieg 

```csharp

Client client = new Client();
client.connect("127.0.0.1", 12345); // ip, port
```

### Nachricht empfangen

```csharp

client.onReceive += new ClientReceiveHandler(
                    (string type, string message) =>
                    {
                        
                    }
                );
```

### Nachricht senden
```csharp

client.send(message, type); // String, String
```