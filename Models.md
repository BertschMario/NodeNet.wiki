## Models

### ServerModel
> The ServerModel is the the main object inside the [Controller](https://github.com/BertschMario/NodeNet/wiki/Controller).  
> It contains useful methods/properties for handling requests and responses.
> 
#### server.req
> The `req` property contains the [Request](https://nodejs.org/docs/latest-v16.x/api/http.html#class-httpclientrequest) object from NodeJs.
#### server.res
> The `res` property contains the [Response](https://nodejs.org/docs/latest-v16.x/api/http.html#class-httpserverresponse) object from NodeJs.
#### server.getBody()
> The `getBody()` method returns the body of the request.
#### server.ok(data?)
> The `ok()` method returns a response with the status code `200` and the given data.
#### server.error(data?, code?)
> The `error()` method returns a response with the given status code and the given data.
#### server.ws.onMessage(callback: (id, payload) => void)
> The `onMessage()` method registers a callback for the websocket message event.
#### server.ws.onClose(callback: (id) => void)
> The `onClose()` method registers a callback for the websocket close event.
#### server.ws.getId()
> The `getId()` method returns the id of the current websocket connection.
#### server.ws.sendTo(id, payload)
> The `sendTo()` method sends a message to the given websocket connection.
#### server.ws.sendAll(payload)
> The `sendToAll()` method sends a message to all websocket connections.
#### server.ws.sendAllExcept(id, payload)
> The `sendToAllExcept()` method sends a message to all websocket connections except the given one.
#### server.ws.addToGroup(groupName, id)
> The `addToGroup()` method adds a websocket connection to a group.
#### server.ws.removeFromGroup(groupName, id)
> The `removeFromGroup()` method removes a websocket connection from a group.
#### server.ws.sendToGroup(groupName, payload)
> The `sendToGroup()` method sends a message to all websocket connections in a group.
#### server.ws.sendToGroupExcept(groupName, id, payload)
> The `sendToGroupExcept()` method sends a message to all websocket connections in a group except the given one.

