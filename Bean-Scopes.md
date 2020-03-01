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
- complete lifecycle of prototype is not managed. Only instantiation is done and initialization methods are called. And then container doesn't keep a record of it.
-  Destruction lifecycle methods are not called. Client is responsible for cleaning up resources in prototype beans.

### Singleton beans with prototype bean dependencies
Check this wiki for more information on using [Method Injection](https://github.com/sanaulla123/sprint-professional-certification/wiki/Method-Injection)

### Web aware scopes
- Request, Session, Application and WebSocket scopes fall under this (when using `XmlWebApplicationContext`)
- Important classes involved in this `DispatcherServlet`, `RequestContextListener`, `RequestContextFilter`, `WebApplicationInitializer`
- Application scope is like singleton but at servletcontext level. A servlet context can have multiple application contexts. 

### Scoped Beans as dependencies
- Relevant when a shorter lived bean is injected into a longer lived scope bean like session scope injected into singleton.
- The same problem we faced between Singleton - Prototype is applicable to other scopes as well.
- To overcome the problem we use proxy object. 
- A proxy object with same public interface as the scoped object is injected. Any calls on the proxy will fetch the real object from relevant scope and invoke the method on the real object.
- Using this proxy object with prototype scope will result in new prototype object on every method call on proxy.
- Use `<aop:scoped-proxy />` between the scoped `<bean>` tag to enable proxy for that object.

### Custom Scopes
- Custom scope should implement the `org.springframework.beans.factory.config.Scope` interface
- Register the custom scope with a name using the method in the `ConfigurableBeanFactory` - either by using `ApplicationContext` instance or in XML



