## Einstieg


### 1. Download
DLL herunterladen: [CommunicationLibrary-0.1.2.zip](https://github.com/TeamKuhl/CommunicationLibrary/releases/download/0.1.2/CommunicationLibrary-0.1.2.zip)

Entpacken

`CommunicationLibrary.dll` in Projektordner kopieren (z.B. `lib` Ordner)

### 2. Verweis

In Visual Studio `Projekt` => `Verweis hinzufügen`

"Durchsuchen" und `CommunicationLibrary.dll` auswählen.

In Klassen, in denen die Library benötigt wird, die Zeile `using CommunicationLibrary;` hinzufügen.

### 3. Client/Server erstellen

#### Server

```csharp

Server server = new Server();
server.start(12345); // port
```
[=> Server](https://github.com/TeamKuhl/CommunicationLibrary/wiki/Server)

#### Client
```csharp

Client client = new Client();
client.connect("127.0.0.1", 12345); // ip, port
```
[=> Client](https://github.com/TeamKuhl/CommunicationLibrary/wiki/Client)
 

