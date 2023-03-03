## Config

> The Config is very important for the application.  
> In it you will define the port, host, ...

> The Config is defined in the startup.ts file.

### Example

```typescript 
...

  config: ServerConfig = {
    name: 'NodeNet Server',               // --required  | The name of your server application
    port: 3000,                           // --required  | The port on which the server will listen
    swagger: {                            // --optional  | If not defined, the swagger will be disabled         
      path: 'api',                        // --required  | The path on which the swagger will be available
      title: 'NodeNet API',               // --optional  | The title of the swagger  
      description: 'NodeNet server API'   // --optional  | The description of the swagger
    }
  };

...
```