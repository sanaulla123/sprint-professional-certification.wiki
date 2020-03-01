### Different Ways to control lifecycle behavior
- Uses `BeanPostProcessor` to process any call back interfaces
- Beans can implement `IntializingBean` and `DisposableBean` interfaces. Override `afterPropertiesSet` for hooking into after initialization and `destroy` for hooking into before destruction
- Using `@PostConstruct` and `@PreDestroy` is the preferred approach
- Another approach by using `init-method`, `destory-method` or `default-init-method`, `default-destroy-method` in XML and by passing the init method name to `@Bean` annotation via Java configuration. 

- Order of execution of initialization, if all methods are used together is:
  - `@PostConstruct` annotation
  - `afterPropertiesSet` method of `InitializingBean`
  - `init-method`

- Order of execution of destroy:
  - `@PreDestroy`
  - `destroy` method of `DisposableBean`
  - `destroy-method`
- Startup and shutdown hooks in Lifecycle of Bean using interfaces- 
  - Lifecycle - start, stop, isRunning
  - LifecycleProcessor 
  - SmartLifecycleProcessor

- Shutting down IoC container
 - Gracefully shutdown IoC container by calling `registerShutdownHook()` method available in `ConfigurableApplicationContext`

### `ApplicationContextAware` and `BeanNameAware`
- When a bean implements `ApplicationContextAware` it gets access to the `ApplicationContext` instance
- `BeanNameAware` provides the name of the bean used in it's definition
- There are other `Aware` interfaces


