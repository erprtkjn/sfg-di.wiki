Welcome to the sfg-di wiki!

The project is all about creating and managing dependency injection. 

We have used all the three ways of injecting dependency:
1. Constructor based injection (recommended)
2. Setter based injection
3. Property based injection

* Usage of @Qualifier to identify the implementation (eg. in constructor parameter)
* Usage of @Primary annotation to identify if no qualifier is present
* Usage of @Profile annotation to choose one bean out of two or more based on "spring.profiles.active=ES"
* Usage of @Controller annotation to mark spring component as Controller
* Usage of @Service annotation to mark spring component as Service
* Usage of @PropertySource to configure multiple properties files.

> To run the application, clone it in your repository and run the SfgDiApplication class.