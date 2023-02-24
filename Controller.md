## Controller

> The Controller is the main entry point for the application.  
> It is responsible for handling all incoming requests and sending the appropriate response.

> Every Controller starts with the `@Controller` decorator.  
> The first parameter is the HTTP method, the second is the path.

> The Controller classname must end with `Controller`. 

> The Controller extends the `IController` class.  
> Within the Controller you need to define the `call` method.  
> It is called when the request is received. 

> The `call` method receives the [Server](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel) object as a parameter.  
> The [Server](https://github.com/BertschMario/NodeNet/wiki/Models#servermodel) object contains useful methods for handling requests and responses.

> Within the `call` method you can use the `dispatch` method to call the corresponding [Service](https://github.com/BertschMario/NodeNet/wiki/Service).  
> All the parameters will be forwarded to the Service.

> The returned data will be packed into a response and sent to the client.
### Example

```typescript
@Controller('[GET]', '/test')
export class TestController extends IController {
  async call(server){
    const data = await this.dispatch('Controller');
    return server.ok(data);
  }
}
```