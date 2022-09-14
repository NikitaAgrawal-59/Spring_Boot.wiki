
Dependency Injection
Like JVM , Spring hs it own container , which helps it to create and store object on demand. 
"ConfigurableApplicationContext" is the one , which is responsible to create the container  and indicate the cllass as a main class. 

@Component : this annotation mark any class as a  bean class.When the application starts it will automatically create the object and keep with it. When user wants the object it will just give the  created object from the container . Which is singletone type. Only one object will get created


@scope(value="prototype") , by using this annotation on a class we are saying , we need the object only when we need in application , it will not create the object in advance. It will create a object on demand and we can  invoke n number of time based on need. 

@autowire :  By using this , we can invoke the object of one class into another class. When we mentioned autowire , its tell the base class , hey you need to connect with the object of another class and use it.  

@Configuration

It search for the type.







[Spring | Autowire | Dependency Injection | Spring Boot](https://www.youtube.com/watch?v=K43qyHJXmWI)
