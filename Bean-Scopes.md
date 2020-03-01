Spring framework supports six scopes:
- singleton - default. Single bean definition results in single object for each IoC container
- prototype - A single bean definition can result in any number of object instances
- request - A object instance from a single bean definition is valid for a lifecycle of a HTTP request.
- session - A object instance from a single bean definition is valid for a lifecycle of a HTTP session.
- application - A object instance from a single bean definition is valid for lifecycle of a ServletContext.
- websocket - A object instance from a single bean definition is valid for lifecycle of a WebSocket

The last four scopes from above are relevant only in a web aware spring application. 
