1. SignalR Overview
     1. Used for realtime communications
     2. It uses WebSocket, Server Side Events or Long Polling mechanism. We have option to keep fall back mechanism or keep only one.
     3. Ports used by Websocket are 80(ws) or 443 (wss)
     4. It uses Remote Procedure Call(RPC) to call function on client.
     5. It calls negotiate function to create connection and find out socket supported.
     6. It call start to establish connection.
     7. Install nuget package asp.net signalR and create class inherited from Hub. Any method in hub is called by Client.
2. Hub Implementation(Server)
     1. Persistent connection: Class inherited from PersistentConnection class
     2. Hub: Class inherted from Hub Class.
     3. .Net core only supports Hub.
     4. There is option to secure This connection and allow only specific user by Authorise attribute in Hub or Overriding Authorisemethod in persistent.
3. Client Implementation
      1. JavaScript Client: With or Without Proxy object
      2. .Net Client e.g. WPF
4. Scale out Options using Backplane for multi server env.
      1. Redis cache
      2. Service bus
      3. SQL DB broker message
5. Server hosting options with Azure SignalR
      1. WebApp
      2. Azure functions
      3. Azure SignalR Rest APi which requires Port 5001 and 5002
6. AzureSignalR Services
      1. AzureSignalr Service support for highly scale managing connections. It can also have integration of Azure Function which is serverless and without managing additional App infrastructure for Hub.
      2. Connect\Disconnect mechanism doesn't support directly however it can be implemented using combination of Event grid subscription and azure function.
      3. It supports over HTTP
      4. Azure Signalr R built on top .net Core and internally it creates hub in cloud .net core based server.
      5. It open default 5 connection to this server which is good for most of the time however it you have large clients e.g. if you have 100,000 clients in total, the connection count can be increased to 10 or 15 for better throughput.
7. Azure SignalR Billing model
      1. Billing is based on No of connections and No of messages
      2. Message size is not limited and message is splitted into multiple messages however it is recommended to use less than 2KB
      3. Message count is greater than 2 KB will be splitted into multiple messages and one message to client to server + no of message from server to client. If it is one to one mapping then it will be 2 messages count per 2 messsage.
      4. Connections are only considered client connections plus default connections set by server e.g. 5 is default
