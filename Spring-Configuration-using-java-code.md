Java Configuration(No XML!)
* • Instead of conﬁguring Spring container using XML
* • Conﬁgure the Spring container with Java code

* Development Process
* 1. Create a Java class and annotate as @Conﬁguration
* 2. Add component scanning support: @ComponentScan (optional)
* 3. Read Spring Java conﬁguration class
* 4. Retrieve bean from Spring container

Step 1: Create a Java class and annotate as @Configuration
```
@Conﬁguration 
public class SportConﬁg { 
}
```

Step 2: Add component scanning support @CommponentScan (Optional Step)
```
@Conﬁguration
@ComponentScan("com.luv2code.springdemo")
public class SportConﬁg { 
} 
```
Step 3: Read Spring Java configuration class
```
AnnotationConﬁgApplicationContext context = 
new AnnotationConﬁgApplicationContext(SportConﬁg.class);
```
Step 4: Retrieve bean from Spring container
```
Coach theCoach = context.getBean("tennisCoach", Coach.class);
```

### Defining Beans with Java Code

Development Process
* 1. Deﬁne method to expose bean
* 2. Inject bean dependencies
* 3. Read Spring Java conﬁguration class
* 4. Retrieve bean from Spring container

Step 1: Define method to expose bean
```
@Conﬁguration
public class SportConﬁg {

   @Bean 
   public Coach swimCoach() {
         SwimCoach mySwimCoach = new SwimCoach();
         return mySwimCoach; 
   }
}
```
Step 2: Inject bean dependencies
```
@Conﬁguration 
public class SportConﬁg {
  @Bean
  public FortuneService happyFortuneService() { 
      return new HappyFortuneService(); 
  } 
  
  @Bean
  public Coach swimCoach() {
      SwimCoach mySwimCoach = new SwimCoach( happyFortuneService() );
      return mySwimCoach; 
  } 
}
```

Step 3: Read Spring Java configuration class
```
AnnotationConﬁgApplicationContext context = 
new AnnotationConﬁgApplicationContext(SportConﬁg.class)
```

Step 4: Retrieve bean from Spring container
```
Coach theCoach = context.getBean("swimCoach", Coach.class);
```

### Injecting Values from Properties File
Development Process
* 1. Create Properties File
* 2. Load Properties File in Spring conﬁg
* 3. Reference values from Properties File

Step 1: Create Properties File
sport.properties (inside src folder)
```
foo.email=myeasycoach@luv2code.com 
foo.team=Awesome Java Coders
```

Step 2: Load Properties file in Spring config
File : sportConfig.java
```
@Conﬁguration
@PropertySource("classpath:sport.properties")
public class SportConﬁg {  
   … 
}
```

Step 3: Reference Values from Properties File

File : SwimCoach.java
```
public class SwimCoach implements Coach {

   @Value("${foo.email}")
   private String email;
  
   @Value("${foo.team}")
   private String team; 
   ... 
}
``` 



