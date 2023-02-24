## Database

> The Database is for communicating with the DB.  
> It is responsible for saving, updating, deleting and retrieving data from the database.

> Every Database starts with the `@Database` decorator.  

> The Database classname must end with `Database`.  
> Important: The Database Name needs to be the same as the Service Name  
> Example: `TestService` -> `TestDatabase`

> The Database extends the `IDatabase` class.  
> Within the Database you need to define the `call` method.  
> It is called when the Service calls the `dispatch` method.  
> The parameters are coming from the Service.

> The returned data will be forwarded to the dispatch method of the Service.


### Example

```typescript
@Database()
export class TestDatabase extends IDatabase {
  async call(serviceData){
    
    // Get / Set / Delete / Update data from the database
    
    return `${serviceData} => Database`;
  }
}
```
