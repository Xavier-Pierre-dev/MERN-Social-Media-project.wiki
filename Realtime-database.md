# 🚀 Realtime database 🚀

## Concern with http request : 

When you use http request and you have a client A whose performs a request to the server then only this client will receive the answer. That mean every other client will not be updated with the last data. That's a concern for a private chat for exemple : 

<div align="center">

[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggTFJcbiAgICBDKGNsaWVudCBCKVxuICAgIEEoY2xpZW50IEEgKSAtLT4gfGh0dHAgcmVxdWVzdHwgQihTZXJ2ZXIpXG4gICAgQiAtLT4gfGh0dHAgcmVzcG9uc2V8IEFcbiAgICBEKGNsaWVudCBDKSIsIm1lcm1haWQiOnt9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggTFJcbiAgICBDKGNsaWVudCBCKVxuICAgIEEoY2xpZW50IEEgKSAtLT4gfGh0dHAgcmVxdWVzdHwgQihTZXJ2ZXIpXG4gICAgQiAtLT4gfGh0dHAgcmVzcG9uc2V8IEFcbiAgICBEKGNsaWVudCBDKSIsIm1lcm1haWQiOnt9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)
</div>

```mermaid
graph LR
    C(client B)
    A(client A ) --> |http request| B(Server)
    B --> |http response| A
    D(client C)
```

In this project i use socket.io for handle this concern. When I'm sending a request to the server using http request, i send also a message to the server with socket.io this message can be considered like a __ping message__ but the __pong answer__ are send to every other client like the schemas : 

<div align="center">

[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggTFJcbiAgICBDKGNsaWVudCBCKVxuICAgIEEoY2xpZW50IEEgKSAtLT4gfGh0dHAgcmVxdWVzdCAmIHNvY2tldCBtc2d8IEIoU2VydmVyKVxuICAgIEIgLS0-IHxodHRwIHJlc3BvbnNlfCBBXG4gICAgRChjbGllbnQgQylcbiAgICBCIC0tPiB8c29ja2V0IG1zZyBub3RpZnl8IENcbiAgICBCIC0tPiB8c29ja2V0IG1zZyBub3RpZnl8IERcbiAgICBcbiIsIm1lcm1haWQiOnt9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggTFJcbiAgICBDKGNsaWVudCBCKVxuICAgIEEoY2xpZW50IEEgKSAtLT4gfGh0dHAgcmVxdWVzdCAmIHNvY2tldCBtc2d8IEIoU2VydmVyKVxuICAgIEIgLS0-IHxodHRwIHJlc3BvbnNlfCBBXG4gICAgRChjbGllbnQgQylcbiAgICBCIC0tPiB8c29ja2V0IG1zZyBub3RpZnl8IENcbiAgICBCIC0tPiB8c29ja2V0IG1zZyBub3RpZnl8IERcbiAgICBcbiIsIm1lcm1haWQiOnt9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)
</div>

```mermaid
graph LR
    C(client B)
    A(client A ) --> |http request & socket msg| B(Server)
    B --> |http response| A
    D(client C)
    B --> |socket msg notify| C
    B --> |socket msg notify| D
    
```

Then Client C & D are notified and will do an http request for ask the data without send a socket message this time. The concept are similar to pusher.io and allow us to have a realtime database even if we use http request. 

## Server.js

Inside __server.js__ we have 2 cors configurations : 

First for our http request : 
```js
const corsOptions = {
    origin: process.env.CLIENT_URL,
    credentials: true,
    'allowedHeaders': ['sessionId', 'Content-Type'],
    'exposedHeaders': ['sessionId'],
    'methods': 'GET,HEAD,PUT,PATCH,POST,DELETE',
    'preflightContinue': false
  }
  app.use(cors(corsOptions));

const server = app.listen(process.env.PORT, () => {
    console.log(`Server started on port ${process.env.PORT}`);
})
```

But we have also one cors configuration for our socket : 
```js
//socket
io = socket(server, {
    cors: {
      origin: process.env.CLIENT_URL,
      methods: ["GET", "POST"],
      credentials: true
    }
  });
```

This detail is important otherwise the socket will not be correctly configured inside the projet. 
Cheatsheet : https://socket.io/docs/v3/emit-cheatsheet/index.html
Github with example : https://github.com/socketio/socket.io

```js
socket.emit('message', "this is a test"); //sending to sender-client only
socket.broadcast.emit('message', "this is a test"); //sending to all clients except sender
socket.broadcast.to('game').emit('message', 'nice game'); //sending to all clients in 'game' room(channel) except sender
socket.to('game').emit('message', 'enjoy the game'); //sending to sender client, only if they are in 'game' room(channel)
socket.broadcast.to(socketid).emit('message', 'for your eyes only'); //sending to individual socketid
io.emit('message', "this is a test"); //sending to all clients, include sender
io.in('game').emit('message', 'cool game'); //sending to all clients in 'game' room(channel), include sender
io.of('myNamespace').emit('message', 'gg'); //sending to all clients in namespace 'myNamespace', include sender
socket.emit(); //send to all connected clients
socket.broadcast.emit(); //send to all connected clients except the one that sent the message
socket.on(); //event listener, can be called on client to execute on server
io.sockets.socket(); //for emiting to specific clients
io.sockets.emit(); //send to all connected clients (same as socket.emit)
io.sockets.on() ; //initial connection from a client.
```
from : https://stackoverflow.com/questions/32674391/io-emit-vs-socket-emit

Inside the project i use : __(pong message)__
```js
io.on("connection", (socket) => {
    console.log(socket.id);
  
    socket.on("join_room", (data) => {
      socket.join(data);
      console.log("User Joined Room: " + data);
    });
  
    socket.on("send_message", (data) => {
      socket.broadcast.to(data.room).emit(`receive_message : ${data.room}`, data.content);
    });
  
    socket.on("disconnect", () => {
      console.log("USER DISCONNECTED");
    });
```

So simply what will happen it's : 
When we receive a message inside __send_message__ room who contain __data__, then we will send back a socket message whose contains __data.content__ to every client inside __data.room__ excluding the sender of the socket.io __send_message__. And this message will target an event who are for value : 
__receive_message : ${data.room}__ . 

## Client part : 
inside __chat.js__ : https://github.com/Xavier-Pierre-dev/MERN-Social-Media-project/blob/main/client/src/components/Private_Chat/Chat.js

we have a method : 
```js
 const receiveMessage_Socket = async () => {
      socket.on(`receive_message : ${RoomId}`, (data) => {...}
```

The message we receive contain a number generated randomly when the client send the socket message to the server, then we use it for update a variable only if (data.random!==randActual), that's allow us to call only one time a method for get the data with an html request :  
```js
  const receiveMessage_Socket = async () => {
      socket.on(`receive_message : ${RoomId}`, (data) => {
        if(data.random!==randActual){
          setrandActual(data.random);
        }
}

  useEffect(()=>{
    dispatch(getRoom(RoomId,1))
  }, [randActual])
```

In opposite we have also an other method call only by the senders of the client whose send a message inside the private chat : __(ping message)__
```js
  //send socket message
  const sendMessage_Socket = async () => {
    let messageContent = {
      room: RoomId,
      content: {
        author: uid,
        message: "message",
        random: Math.random(),
      },
    };
    console.log("sendmsg msg :", messageContent);
    await socket.emit("send_message", messageContent);

  };
``` 
___
## Flow Chart : 
<div>

[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcbiAgICBBKENsaWVudCBBIDogRW50ZXIgaW5zaWRlIHRoZSByb29tKS0tPkIoMSA6IHNldERhdGEpXG4gICAgQi0tPkMoMiA6IGRpcGF0Y2ggYWRkUm9vbSBkYXRhKVxuICAgIEMtLT5EKDMgOiBzZXRNZXNzYWdlICYgc2V0Um9vbUlkKVxuICAgIEcoZSBpbnB1dCBjb250YWluIHRleHQgd3JpdGUgYnkgdGhlIHVzZXIgQ2xpZW50IEEpLS0-fG9uQ2xpY2t8RihzZW5kTWVzc2FnZSlcbiAgICBGLS0-fHNlbmRNZXNzYWdlIHRoaXJkIDogZGlzcGF0Y2ggYWRkTWVzc2FnZXxEXG4gICAgRC0tPlQoVXBkYXRlIHZpZXcpXG4gICAgRi0tPnxzZW5kTWVzc2FnZV9zb2NrZXR8SChzZW5kTWVzc2FnZV9Tb2NrZXQpXG4gICAgRi0tPnxzZW5kTWVzc2FnZSBmaXJzdCA6IGh0dHAgcmVxdWVzdHxKKHNlbmRNZXNzYWdlX1NvY2tldClcbiAgICBKLS0-fHNlbmRNZXNzYWdlIHNlY29uZCA6IGh0dHAgcmVzcG9uc2V8RlxuICAgIEgtLT58cGluZyBtZXNzYWdlfEooU2VydmVyKVxuICAgIEotLT58cG9uZyBtZXNzYWdlIG5vdGlmaWNhdGlvbnxLKENsaWVudCBCIDogcmVjZWl2ZU1lc3NhZ2VfU29ja2V0KVxuICAgIEotLT58cG9uZyBtZXNzYWdlIG5vdGlmaWNhdGlvbnxMKENsaWVudCBDIDogcmVjZWl2ZU1lc3NhZ2VfU29ja2V0KVxuICAgIEstLT58c2V0cmFuZEFjdHVhbCBvbmx5IG9uZSB0aW1lfE0oZGlzcGF0Y2ggZ2V0Um9vbSlcbiAgICBNLS0-fGh0dHAgcmVxdWVzdC9odHRwIHJlc3BvbnNlIHdpdGggc2VydmVyIHRoZW58TyhzZXRNZXNzYWdlICYgc2V0Um9vbUlkKVxuICAgIE8tLT5SKHVwZGF0ZSB2aWV3KVxuICAgIEwtLT58c2V0cmFuZEFjdHVhbCBvbmx5IG9uZSB0aW1lfFAoZGlzcGF0Y2ggZ2V0Um9vbSlcbiAgICBQLS0-fGh0dHAgcmVxdWVzdC9odHRwIHJlc3BvbnNlIHdpdGggc2VydmVyIHRoZW58UShzZXRNZXNzYWdlICYgc2V0Um9vbUlkKVxuICAgIFEtLT5TKFVwZGF0ZSB2aWV3KVxuIiwibWVybWFpZCI6e30sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcbiAgICBBKENsaWVudCBBIDogRW50ZXIgaW5zaWRlIHRoZSByb29tKS0tPkIoMSA6IHNldERhdGEpXG4gICAgQi0tPkMoMiA6IGRpcGF0Y2ggYWRkUm9vbSBkYXRhKVxuICAgIEMtLT5EKDMgOiBzZXRNZXNzYWdlICYgc2V0Um9vbUlkKVxuICAgIEcoZSBpbnB1dCBjb250YWluIHRleHQgd3JpdGUgYnkgdGhlIHVzZXIgQ2xpZW50IEEpLS0-fG9uQ2xpY2t8RihzZW5kTWVzc2FnZSlcbiAgICBGLS0-fHNlbmRNZXNzYWdlIHRoaXJkIDogZGlzcGF0Y2ggYWRkTWVzc2FnZXxEXG4gICAgRC0tPlQoVXBkYXRlIHZpZXcpXG4gICAgRi0tPnxzZW5kTWVzc2FnZV9zb2NrZXR8SChzZW5kTWVzc2FnZV9Tb2NrZXQpXG4gICAgRi0tPnxzZW5kTWVzc2FnZSBmaXJzdCA6IGh0dHAgcmVxdWVzdHxKKHNlbmRNZXNzYWdlX1NvY2tldClcbiAgICBKLS0-fHNlbmRNZXNzYWdlIHNlY29uZCA6IGh0dHAgcmVzcG9uc2V8RlxuICAgIEgtLT58cGluZyBtZXNzYWdlfEooU2VydmVyKVxuICAgIEotLT58cG9uZyBtZXNzYWdlIG5vdGlmaWNhdGlvbnxLKENsaWVudCBCIDogcmVjZWl2ZU1lc3NhZ2VfU29ja2V0KVxuICAgIEotLT58cG9uZyBtZXNzYWdlIG5vdGlmaWNhdGlvbnxMKENsaWVudCBDIDogcmVjZWl2ZU1lc3NhZ2VfU29ja2V0KVxuICAgIEstLT58c2V0cmFuZEFjdHVhbCBvbmx5IG9uZSB0aW1lfE0oZGlzcGF0Y2ggZ2V0Um9vbSlcbiAgICBNLS0-fGh0dHAgcmVxdWVzdC9odHRwIHJlc3BvbnNlIHdpdGggc2VydmVyIHRoZW58TyhzZXRNZXNzYWdlICYgc2V0Um9vbUlkKVxuICAgIE8tLT5SKHVwZGF0ZSB2aWV3KVxuICAgIEwtLT58c2V0cmFuZEFjdHVhbCBvbmx5IG9uZSB0aW1lfFAoZGlzcGF0Y2ggZ2V0Um9vbSlcbiAgICBQLS0-fGh0dHAgcmVxdWVzdC9odHRwIHJlc3BvbnNlIHdpdGggc2VydmVyIHRoZW58UShzZXRNZXNzYWdlICYgc2V0Um9vbUlkKVxuICAgIFEtLT5TKFVwZGF0ZSB2aWV3KVxuIiwibWVybWFpZCI6e30sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)
</div>

```mermaid
graph TD
    A(Client A : Enter inside the room)-->B(1 : setData)
    B-->C(2 : dipatch addRoom data)
    C-->D(3 : setMessage & setRoomId)
    G(e input contain text write by the user Client A)-->|onClick|F(sendMessage)
    F-->|sendMessage third : dispatch addMessage|D
    D-->T(Update view)
    F-->|sendMessage_socket|H(sendMessage_Socket)
    F-->|sendMessage first : http request|J(sendMessage_Socket)
    J-->|sendMessage second : http response|F
    H-->|ping message|J(Server)
    J-->|pong message notification|K(Client B : receiveMessage_Socket)
    J-->|pong message notification|L(Client C : receiveMessage_Socket)
    K-->|setrandActual only one time|M(dispatch getRoom)
    M-->|http request/http response with server then|O(setMessage & setRoomId)
    O-->R(update view)
    L-->|setrandActual only one time|P(dispatch getRoom)
    P-->|http request/http response with server then|Q(setMessage & setRoomId)
    Q-->S(Update view)
    
```
