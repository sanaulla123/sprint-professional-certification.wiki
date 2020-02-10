## What id DI?
Dependency injection is a process whereby objects define their dependencies only through:
- constructor arguments.
- arguments to a factory method.
- properties that are set on the object after it is constructed or returned from factory method.

In this process, the container manages the construction of the object and its dependencies rather than the object itself setting the dependencies. 

It is also called Inversion of Control (IoC). Spring is called as DI or IoC Container.

You often hear the term *Bean* commonly used in Spring context. A Bean is an object that is created and managed by the Spring IoC container. 

```
class MyBean{
  MyBeanTwo bean2;
  MyBeanThree bean3;

  //DI via the constructor
  public MyBean(MyBeanTwo bean2, MyBeanThree bean3) {
    this.bean2 = bean2; 
    this.bean3 = bean3;
  }

  //DI via the properties using their setters 
  public void setBean2(MyBeanTwo bean2) { this.bean2 = bean2; }
  public void setBean3(MyBeanThree bean3) { this.bean3 = bean3; }

  //DI via the Factory method
  public MyBean build(MyBeanTwo bean2, MyBeanThree bean3){
    //You can use constructor or properties setter to set the dependencies
    MyBean myBean = new MyBean(bean2, bean3);
    return myBean;
  }

}
```
## Advantages
- prevents tight coupling between the dependencies
- easier to test
- easier to customize and extend as dependencies can be dynamically bound based on certain parameters.

## Implementation in Spring
`org.springframework.beans` and `org.springframework.context` packages contain the classes which form the basis for Spring's IoC container. 
Managing of object is achieved using `BeanFactory`. `ApplicationContext` is an implementation of `BeanFactory` which provides more enterprise level functionality. `ApplicationContext` adds support for:
- integration with AOP
- Message resource handling
- Event publication
- Special implementations like `WebApplicationContext` which adds specialty layers.
