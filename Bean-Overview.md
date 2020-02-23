- In XML configuration bean can be named using id/name attribute 
- Default bean name - simple class name's initial character is turned to lower case

**Instantiation with a Constructor**
- default constructor might be needed for bean creation

** Instantiation with static factory method **
```
public class MyServiceWithStaticMethod {

    private static MyServiceWithStaticMethod myServiceWithStaticMethod
            = new MyServiceWithStaticMethod();

    private MyServiceWithStaticMethod() {}
    public static MyServiceWithStaticMethod getInstance(){
        return myServiceWithStaticMethod;
    }

    public void doWork(){
        System.out.println("Doing work...");
    }
}
```
Bean definition:
```
<bean id="myServiceBeanWithStaticMethod" 
          class="info.sanaulla.MyServiceWithStaticMethod"
          factory-method="getInstance"></bean>
```