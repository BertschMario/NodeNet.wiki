## Service

> The Service is the main logic of the application.  
> It is responsible for transforming, validating and communicating with the database  
> and returning the appropriate data.

> Every Service starts with the `@Service` decorator.

> The Service classname must end with `Service`.  
> Important: The Service Name needs to be the same as the Controller Name  
> Example: `TestController` -> `TestService`

> The Service extends the `IService` class.  
> Within the Service you need to define the `call` method.  
> It is called when the Controller calls the `dispatch` method.  
> The parameters are coming from the Controller.

> Within the `call` method you can use the `dispatch` method to call the corresponding [Database](https://github.com/BertschMario/NodeNet/wiki/Database).  
> All the parameters will be forwarded to the Database.

> The returned data will be forwarded to the dispatch method of the Controller.

### Example

```typescript 
@Service()
export class TestService extends IService {
  async call(controllerData){
    
    // Transform / Validate / Communicate with the database
    
    return await this.dispatch(`${controllerData} => Service`);
  }
}
```