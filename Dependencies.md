## Dependency Injection
It is a process where by the object define their dependencies through constructor arguments or arguments to factory method or using the setters of their properties. The container then initialized the object and it dependencies and then set's them using the available options. 

Two options available:
- Constructor based DI
- Setter based DI

### Constructor based DI
- the dependencies are wired via the constructor of the bean:
```
public class MyBean {
    private BeanOne beanOne;
    private BeanTwo beanTwo;

    public MyBean(BeanOne beanOne, BeanTwo beanTwo){
        this.beanOne = beanOne;
        this.beanTwo = beanTwo;
    }

    public void work(){
        beanOne.work();;
        beanTwo.work();
    }
}
```
Constructor DI in XML configuration can be achieved in multiple ways. Consider constructing the below bean via constructor DI
```
public class AnotherBean {
    private String message;
    private Integer times;

    public AnotherBean(String message, Integer  times){
        this.message = message;
        this.times = times;
    }

    public void print(){
        IntStream.range(1, times + 1)
                .boxed()
                .forEach(index -> System.out.println(this.message));
    }
}
```
- Using the type of the constructor argument
```
<bean id="anotherBean" class="info.sanaulla.di.AnotherBean">
  <constructor-arg type="java.lang.Integer" value="3"/>
  <constructor-arg type="java.lang.String" value="Hello World using type" />
</bean>
```
If constructor arguments have same type then we use either the constructor argument name or constructor argument position in the argument list

- Using the name of the constructor argument
```
<bean id="anotherBean3" class="info.sanaulla.di.AnotherBean">
  <constructor-arg name="times" value="4"/>
  <constructor-arg name="message" value="Hello world using name" />
</bean>
```

- Using the index of the constructor argument
```
<bean id="anotherBean2" class="info.sanaulla.di.AnotherBean">
  <constructor-arg index="1" value="4"/>
  <constructor-arg index="0" value="Hello world using index" />
</bean>
```
### Setter based DI
The dependencies are wired by calling the setter methods of the properties after the bean object has been instantiated. Consider the bean below:
```
public class SetterBasedBean {
    private BeanOne beanOne;

    public void setBeanOne(BeanOne beanOne){
        this.beanOne = beanOne;
    }
    public BeanOne getBeanOne(){
        return this.beanOne;
    }
}
```
It's bean definition in XML is:
```
<bean id="beanOne" class="info.sanaulla.di.BeanOne"></bean>
<bean id="setterBean" class="info.sanaulla.di.SetterBasedBean">
  <property name="beanOne" ref="beanOne" />
</bean>
```

### Important Notes
> Since you can mix constructor-based and setter-based DI, it is a good rule of thumb to use constructors for mandatory dependencies and setter methods or configuration methods for optional dependencies. Note that use of the @Required annotation on a setter method can be used to make the property be a required dependency; however, constructor injection with programmatic validation of arguments is preferable.

### Dependency Resolution process
- `ApplicationContext` is created and initialized with bean configuration metadata
- Singleton scoped beans are created when the container is created, others are created when requested.
- Runtime error might be seen when creating the dependency graph
- If there is a circular dependency, it can be over come by using setting injection

### Dependencies and configuration
Different types of values that can be injected for constructor args and properties:
- references to other managed beans
- primitives like int, long, double and string
- collections
- null and empty string

#### Using `idref`
- Beans refer to other beans using their `id` attribute value like:
```
<bean id="myBean" class =""> </bean>
<bean id="myOtherBean" class="">
  <property name="myBeanProp" value="myBean" />
</bean>
```
The same can be achieved using the `idref` attribute like:
```
<bean id="myOtherBean" class="">
  <property name="myBeanProp">
    <idref bean="myBean" />
  </property>
</bean>
```

- Use `depends-on` to enforce the initialization order between beans
- `lazy-init` on single bean definition or `default-lazy-init` at the beans level for Lazy initialized beans
