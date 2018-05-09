
Nimbus framework initial version has main focus on base setup with configuration and properties required for its framework and dependent technologies which  include 
Java8,Spring Framework,MongoDB,MicroServices,Jackson,Junit, Angular UI and Karma Jasmine for its tesing,Docker,Maven,Drools,SwaggerUI,Mockito,Slf4j,Lombok,BPM Activiti and Query DSL. parent project has all required properties and 
core project has all the dependecies,configurations and common entities for stack. Next step would be implement the business specified projects extending these projects without need of doing configuration seperately. 

Nimbus framework internally uses many technolgies built on Spring core annotation based and used many spring integration layers to integrate other technologies like Rest Services, MongoDB.
This is a spring boot applciation which eases the configuration.used Reflection API

The core project has customized the mongodb layer with spring framework by including json converters usign Jackson, time zone converters and serializers.

This framework has configured other techonolgies and separated the activiti bpm and query dsl for configurations which can be used in only specific business flows and rest of the common cofigurations included in core project only.
