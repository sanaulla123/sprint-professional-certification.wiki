- Most beans are singletons
- collaboration between beans happen by declaring one bean as a property of another bean. This is problematic when the bean lifecycles are different
- the collaboration becomes difficult when a singleton bean depends on non-singleton (prototype based) bean because the singleton bean is initialized only once and hence the non-singleton bean will be set only first time. But newer instances of non-singleton bean are not registered with singleton bean
- there are two solutions for this problem:
   - Making the singleton bean aware of the container so that it can request a newer non-singleton instance from the container
   - Lookup method injection where the container override's abstract method on the container managed bean and returns the desired bean instance from the container. 
- Lookup method injection is not possible in cases where beans are configured in a configuration class with `@Bean` annotation. Because in this case the Spring container is not responsible for the initialization of the bean and hence it doesn't create a subclass at runtime.

Let us look at these solutions below:

### Making bean container aware
### Lookup Method Injection
