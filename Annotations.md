The following listing (from src/main/java/com/example/schedulingtasks/SchedulingTasksApplication.java) shows the application class:

`package com.example.schedulingtasks;`

`import org.springframework.boot.SpringApplication;`
`import org.springframework.boot.autoconfigure.SpringBootApplication;`
`import org.springframework.scheduling.annotation.EnableScheduling;`

`@SpringBootApplication`
`@EnableScheduling`
`public class SchedulingTasksApplication {`

	`public static void main(String[] args) {`
		`SpringApplication.run(SchedulingTasksApplication.class);`
	`}`
`}`

Here: 
**@SpringBootApplication** is a convenience annotation that adds all of the following:

@**Configuration**: Tags the class as a source of bean definitions for the application context.

@**EnableAutoConfiguration**: Tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings. For example, if spring-webmvc is on the classpath, this annotation flags the application as a web application and activates key behaviors, such as setting up a DispatcherServlet.

@**ComponentScan**: Tells Spring to look for other components, configurations, and services in the com/example package, letting it find the controllers.

The @**EnableScheduling **annotation is used to enable the scheduler for your application. This annotation should be added into the main Spring Boot application class file. It means that the application will be run again again in fixed amount of time.

The @**ComponentScan **annotation is used to automatically create beans for every class annotated with @Component,@Named, @Service, @Controller, @RestController, @Repository, ... and adds them to the Spring container (allowing them to be @Autowired)

@**EntityScan **: Set the packages scanned for JPA entities.
Set the initial entity set used with Spring Data MongoDB, Neo4j, Cassandra and Couchbase mapping contexts.

@**Component **(From Spring 2.5 annotation-based dependency injection was introduced, which automatically scans and register classes as Spring bean which is annotated using @Component annotation. This means you don’t to declare that bean using the <bean&gt; tag and inject the dependency, it will be done automatically by Spring.) is subdivided into multiple annotations:
  1) @**Controller **- @Component annotation does let’s see what does  @Service, @Controller, and @Repository annotation do. They are nothing but the specialized form of @Component annotation for certain situations. Instead of using @Component on a controller class in Spring MVC, we use @Controller , which is more readable and appropriate.
  2) @**Service **- , @Service is used to annotated classes which hold business logic in the Service layer , for aceessing the database
  3) @**Repository** - this bean post processor adds an advisor to any bean that’s annotated with @Repository so that any platform-specific exceptions are caught and then rethrown as one of Spring’s unchecked data access exceptions.
  4) @**Named **- @Named works the same as @Component. However, the annotations @Controller, @Service, and @Repository are more specific.
   Many components, like Spring's DispatcherServlet (MVC configuration in WebApplicationContext) aren't looking for Component, they are looking for 
   @Controller. So when it scans your class, it won't find it in @Named. In a similar fashion, transaction management with @Transactional looks for 
   @Service and @Repository, not for the more generic @Component
