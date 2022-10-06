It allows avoiding heavy configuration of XML which is present in spring.
In Spring most of the configuration were through XMl , which was tedious. But in Spring boot Freamework we have annotation , which   helps to reduce the use of XML

Annotation are form of metadata , which provides data  to a program
annotations are used to provide supplemental information about a program

**@autowire**
By using this , we can invoke the object of one class into another class. When we mentioned autowire , its tell the base class , hey you need to connect with the object of another class and use it.  

It is being using with setter method, instance veriable , constructer , which tells the base class, its depend on the  beans of other class. 

**@Controller**
It behave as a controller class in MVC. It is responsible to take HTTP request and do the necessary action and forward to the respective class.By adding this, it will indicate the class as a controller class.

**@SpringBootApplication **
This is the starting point of the application
This is a class level Annotation
It is used in Main class of the project . It helps to initialize the Spring framework and Spring boot Application
It helps in enabling auto configuration which is the specialty of  spring boot framework
It creates context
It helps in launching the spring boot context

@SpringBootApplication = @EnableAutoConfiguration + @ComponentScan + @Configuration

**@Congiguration**
It is a class level annotation
it makes a class as a configuration class. Means this class is a source of bean
by using this the spring container will be responsible for managing the bean.
It can return bean by using and getter/methods

**@Bean**
By indicating this, we say create bean for this , on which it has been implemented. It Goes with @Configuration Annotation
Its a method level annotation

@Configuration
public class config{

@Bean --------------> this will help to create bean for Student class
Student getStudent(){
    return new Student();
}

}

**@AutoWire**
Automatically wire/connect the bean who needs it. 
It will inject the dependency.
By using this , we can invoke the object of one class into another class. When we mentioned autowire , its tell the base class , hey you need to connect with the object of another class and use it.  

****@Component****

It is a class level. If we use this , we don't need to write @Bean above any method. It will take it as its component and will create the object of the class.  
One way of autowiring is : @Bean + @Autowire
other way is @Component + @autowire

**@ComponentScan**
It is used to intract with the class present in different package. @Component works only with same package where as @Component scan works for diff package interaction. This will create bean for the class present in different package. 

https://www.youtube.com/watch?v=QT0LpYCpIFk








