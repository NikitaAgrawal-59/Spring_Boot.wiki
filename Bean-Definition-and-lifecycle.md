In Spring, the objects that form the backbone of your application and that are managed by the Spring IoC container are called beans. A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container.

The lifecycle of any object means when & how it is born, how it behaves throughout its life, and when & how it dies Similarly, the bean life cycle refers to when & how the bean is instantiated, what action it performs until it lives, and when & how it is destroyed

It is managed by Spring container. In overall when User run program , bean got created inside container based on request and do the dependency injection. It will get deleted when the container will get destroyed.

3 ways we can do bean initialization . By XML, By code, By Annotation.

Using Annotation @PostConstruct -> This need to be call before init() , for the container initialization @PreDestroy -> This needs to be call before destory) , for the container destruction. To invoke the destroy() method we have to call the close() method of ConfigurableApplicationContext. --> This will internally invoke the init() and then destroy.

Link : https://www.geeksforgeeks.org/bean-life-cycle-in-java-spring/