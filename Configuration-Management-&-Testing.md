### Advanced Component Configuration

<br/>
The container allows properties to be injected by value - these get converted to the required type at run-time. But sometimes its necessary to have different configuration values for eg Test-time vs Production. 

One way to achieve this is to use a SpringPropertyPlaceholderConfigurer. Declare place-holders, as follows: 

```xml
<component class="Knight" key="knight">        
    <property name="damselsRescued" value="${damsels.rescued}"/>
</component>
```    

<br/>

####Create a properties file with the values, as follows: 

```xml
 damsels.rescued=12
 hasHorseWillTravel=no
```


<br/>
####And then attach it as follows: 

```objective-c
SpringComponentFactory factory = [[SpringXmlComponentFactory alloc] initWithConfigFileName:@"MiddleAgesAssembly.xml"];
SpringPropertyPlaceholderConfigurer* configurer = [SpringPropertyPlaceholderConfigurer configurer];
[configurer usePropertyStyleResource:[SpringBundleResource withName:@"SomeProperties.properties"]];
[factory attachMutator:configurer];

Knight* knight = [[SpringXmlComponentFactory defaultFactory] componentForKey:@"knight"];
//This now contains the value from the properties file. 
NSUInteger damselsRescued = knight.damselsRescued
```

