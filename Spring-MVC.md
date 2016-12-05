* One of the most popular Java Web Enterprise Software Development Framework.
* Integrates very well with 3rd party libraries
* Uses DI for object relations

###Model 
Closer to data or database.

###View
Presentation Layer & mostly deals with content presentation on html,jsp pages 

###Controller
Intelligent part of the system, connects model to views.

Spring MVC is web development framework which used DI & have MVC Architecture.

##Components
###DispatcherServlet
* This is a class provided by Spring Framework. ( spring-webmvc jar)
* This routes HTTP REQUEST to right controller.
* Controller sends back data ( fetching from models ) along with view name.
* DS finds right view template from view name.
* DS merges model data to view file & sends the resultant HTML to user

###Controller
* There can be many controllers

* Provided by Spring MVC framework