IcyWind.Chat allows for custom Authentication methods to be used.

You will need to create your own Authentication Class.

# Example Auth Class
Note: AuthCred (from Connect/ConnectSSL) is available in this class as 'AuthCred'
```cs
namespace IcyWind.Demo.SASL
{
    internal class ExampleAuth : BaseAuth
    {
        public override string AuthMethod => "ExampleAuth";

        public ExampleAuth(ChatClient client) : base(client, client.AuthCred) { }

        public override void HandleAuth()
        {
            string result;
            //... (compute the "raw xml string" to send to the server)
            ChatClient.TcpClient.SendString(result);
        }
    }
}
```
# Using the Auth Class
Note the name AddSASLAuth is currently misleading, as it actually SETS that to be the only SASL auth method supported.
This means the Auth methods like "PLAIN" will no longer be active. This will be fixed in the future.
```cs
ChatClient xmpp;
//...
xmpp.AddSASLAuth(new ExampleAuth(xmpp));
```