## Models

### ServerModel
> The ServerModel is the the main object inside the [Controller](https://github.com/BertschMario/NodeNet/wiki/Controller).  
> It contains useful methods/properties for handling requests and responses.
> 
> ### server.req
> The `req` property contains the [Request](https://nodejs.org/docs/latest-v16.x/api/http.html#class-httpclientrequest) object from NodeJs.
> 
> ### server.res
> The `res` property contains the [Response](https://nodejs.org/docs/latest-v16.x/api/http.html#class-httpserverresponse) object from NodeJs.
> 
> ### server.getBody()
> The `getBody()` method returns the body of the request.
> 
> ### server.ok(data?)
> The `ok()` method returns a response with the status code `200` and the given data.
> 
> ### server.error(data?, code?)
> The `error()` method returns a response with the given status code and the given data.



