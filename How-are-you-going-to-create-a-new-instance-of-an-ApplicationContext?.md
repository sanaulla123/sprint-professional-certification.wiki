`ApplicationContext` instance can be created by using one of it's implementations namely:
- ClassPathXmlApplicationContext
- FileSystemXmlApplicationContext

by providing the location for the XML bean configuration metadata. 

One can define the configuration metadata in Groovy DSL as well. In that case we make use of `GenericGroovyApplicationContext` to create an instance of `ApplicationContext`

Below we are using `ClassPathXmlApplicationContext`:

### my-beans.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="myServiceBean" class="info.sanaulla.MyService">
        <constructor-arg name="message" value="'Default message'"></constructor-arg>
    </bean>
</beans>
```

### MyService.java
```
package info.sanaulla;

public class MyService {

    String message;
    public MyService(String message){
        this.message = message;
    }

    public void doSomeWork(){
        System.out.println("Message is " + message);
    }
}
```

### Instantiation
```
package info.sanaulla;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class IoCContainerDemo {

    public static void main(String[] args) {
        ApplicationContext applicationContext = 
                new ClassPathXmlApplicationContext("my-beans.xml");
        MyService myServiceBean = (MyService) 
                applicationContext.getBean("myServiceBean");
        myServiceBean.doSomeWork();
    }
}
```

You can see from the above code that we can access any bean we need by using the `getBean` method. 
