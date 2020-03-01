Spring framework supports six scopes:
- singleton - default. Single bean definition results in single object for each IoC container
- prototype - A single bean definition can result in any number of object instances
- request - A object instance from a single bean definition is valid for a lifecycle of a HTTP request.
- session - A object instance from a single bean definition is valid for a lifecycle of a HTTP session.
- application - A object instance from a single bean definition is valid for lifecycle of a ServletContext.
- websocket - A object instance from a single bean definition is valid for lifecycle of a WebSocket

The last four scopes from above are relevant only in a web aware spring application. 

### Singleton Scope
- only one shared instance of the bean exists per container
- slightly different from GoF singleton because GoF singleton is strictly single instance per class loader. But in spring it is single instance of the bean per container. 
- We are not restricting the class should have only one instance. Instead the restriction is on the bean i.e the bean has only one instance in the container.
### Prototype Scope
- a new bean instance is created each time the bean is requested either via injecting into another bean or by explicitly calling `getBean`
- Prototype - for all stateful beans and Singleton for all stateless beans


