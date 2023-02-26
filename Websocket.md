## Websocket

> It is very simple to create a Websocket Server with NodeNet.  
> First you need to create a new [Controller](https://github.com/BertschMario/NodeNet/wiki/Controller) and use the method "[WS]".  
> Now the Websocket is already done, the only thing left is to listen on the events.

> There are three main events:
> - `connect` - when a new client connects the call method is called like a normal Controller
> - `disconnect/Error` - when a client disconnects the callback method [Server.ws.onClose](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel) is called
> - `message` - when a client sends a message the callback method [Server.ws.onMessage](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel) is called

> Every client gets a unique ID which is accessible via [Server.ws.getId](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)  
> The ID is used to identify the client and/or to send messages to a specific client.  
> With our websocket it is also possible to add clients to groups. 

> Groups are used to send messages to multiple clients at the same time.  
> - To add a client to a group you can use the method [Server.ws.addToGroup](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)  
> - To remove a client from a group you can use the method [Server.ws.removeFromGroup](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)  
> - To send a message to a group you can use the method [Server.ws.sendToGroup](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)  
> - To send a message to a group except one client you can use the method [Server.ws.sendToGroupExcept](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)  

> - It is also possible to send messages without a group.  
> - To send a message to a client you can use the method [Server.ws.sendTo](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)  
> - To send a message to all clients you can use the method [Server.ws.sendAll](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)  
> - To send a message to all clients except one client you can use the method [Server.ws.sendAllExcept](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)  

> When a user disconnects, the server will automatically remove him from all groups.

> Detailed ServerWS model: [Server](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel)

### Example

```typescript
@Controller('[WS]', '/test')
export class TestController extends IController {
  async call(server){
    const id = server.ws.getId();
    server.ws.addToGroup('testGroup', id);
    
    server.ws.sendToGroupExcept('testGroup', id, { userJoined: id });
    
    server.ws.onMessage(async (data) => {
        server.ws.sendToGroup('testGroup', { message: data });
    });
    
    server.ws.onClose(async () => {
        server.ws.sendToGroup('testGroup', { userLeft: id });
    });
  }
}
```