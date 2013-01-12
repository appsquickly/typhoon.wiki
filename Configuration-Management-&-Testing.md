[[Assembling-Components]] | [[Using-Assembled-Components]] | [[Incorporating]] | **Configuration-Management-&-Testing**
<br/>

##Advanced Component Configuration

<br/>
The container allows properties to be injected by value - these get converted to the required type at run-time. But sometimes its necessary to have different configuration values for eg Test-time vs Production. 

One way to achieve this is to use a <a href="http://jasperblues.github.com/spring-objective-c/api/Classes/SpringPropertyPlaceholderConfigurer.html">SpringPropertyPlaceholderConfigurer</a>. Declare place-holders, as follows: 

```xml
<component class="Knight" key="knight">        
    <property name="damselsRescued" value="${damsels.rescued}"/>
</component>
```


####Create a properties file with the values, as follows: 

```yaml
damsels.rescued=12
hasHorseWillTravel=no
```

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
<br/>
## Asynchronous Integration Testing

It's very common for iOS & OSX applications to have components that collaborate with the main thread via background threads. One example is making a network request on a background thread, and then updating the user interface with new data when it completes. 

Creating an integration test for this can be achieved as follows: 

```objective-c
- (void)test_should_retrieve_a_weather_report_given_a_valid_city
{
    [weatherClient loadWeatherReportFor:@"Manila" delegate:delegate];
    assertWillHappen(delegate.weatherReport != nil);
    NSLog(@"################### Result: %@", delegate.weatherReport);
}
```

. . more integration testing features are in the back-log. 