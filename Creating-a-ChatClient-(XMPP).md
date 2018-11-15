# Creating the XMPP Client
IcyWind.Chat was designed for usage with League of Legends; however, this library should still be able to connect to other XMPP servers just fine.

## Connecting with SSL
There are two ways to connect with ssl.
```cs
IPEndPoint endPoint;
//...
var xmpp = new ChatClient(endPoint);
```
or
```cs
IPEndPoint endPoint;
//...
var xmpp = new ChatClient(endPoint, true);
```
## Connecting without SSL
```cs
IPEndPoint endPoint;
//...
var xmpp = new ChatClient(endPoint, false);
```


