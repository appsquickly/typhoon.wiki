# Assembling Components

<br/>

## Code Completion

Basic code-completion is provided, initially with an XML schema. This works in AppCode, but the Xcode XML editor doesn't resolve schemas, it seems.

Components can be declared in any order (the order best for humans), and the container will work out how to 
resolve them. 

```xml
<assembly xmlns="http://jasperblues.github.com/spring-objective-c/schema/assembly"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://jasperblues.github.com/spring-objective-c/schema/assembly
          http://www.appsquick.ly/schema/assembly.xsd">
</assembly>
```
  
  

### Properties injected by reference: 

The container will look up the component matching the required key. This feature is useful when you want to 
have multiple implementations of a protocol. 

```xml
<component class="Knight" key="knight">
    <property name="quest" ref="quest">      
</component>
```    


  
  
### Properties injected by value: 

Properties can be injected by value with scalar types. The container will look up the required class or primitive type. It's easy to register your own additional converters.

This makes it possible to have components configured for eg "Test" vs. "Production" scenarios and provides a 
good compromise between pure unit testing and integration testing. 

```xml
<component class="Knight" key="knight">
   <!-- Type NSUInteger -->
    <property name="damselsRescued" value="12"/>
    <!-- Type NSURL -->
    <property name="imageUrl" value="http://www.appsquick.ly/theQuest.jpg">
</component>
```


  
  
### Property injection call-backs: 

With an objective-c initializer we can perform some work after the arguments have been supplied. However, 
with property setters, this is not possible. Therefore the container provides a way to invoke a method before
or after property injection. For example, in the case of a RootViewController, you can assert that the view is
not nil, before injecting child view controllers. 

```xml
<component class="CampaignQuest" before-property-injection="questBeforePropertyInjection"
           after-property-injection="questAfterPropertyInjection"/>
```


  
  
## Initializer Injection

Besides property injection, initializer injection is supported. For this style, supplying scalar values is not
quite as good, because the objective-C runtime doesn't supply type introspection on method parameters. Thus, 
for non-primitive types, you must supply the required-class. 

```xml
<component class="CavalryMan" key="anotherKnight">
    <initializer selector="initWithQuest:">
        <argument parameterName="quest" ref="quest"/>
        <argument parameterName="hasHorseWillTravel" value="12"/>
        <argument parameterName="imageUrl" value="http://www.appsquick.ly" required-class="NSURL" />
    </initializer>    
</component>
```