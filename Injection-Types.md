An application is assembled in the following ways: 

* By linking collaborating classes together
* By injecting simple objects and primitive values, in order to perform ***configuration***

#Injecting other Components

Typhoon can be used for injecting built components, in the following two ways: 

### By Type

Injection can be done by matching the required-type, as follows: 

```objective-c
- (id)knight
{
    return [TyphoonDefinition withClass:[Knight class] configuration:^(TyphoonDefinition *definition) {
        [definition injectProperty:@selector(quest)];
    }];
} 
```

. . Typhoon will find the component that matches the required type. This type of short-hand is only available for properties. *(Objective-C run-time does not provide type information for ordinary methods). 

**see also:** [[Autowiring]]

### By Reference

Injection can be done by reference. This is useful in the common requirement you have multiple components matching the same class or protocol. The injection is done by referencing a method in the assembly, meaning you can use all of your IDE refactoring tools, as you normally would. 

```objective-c
- (id)knight
{
    return [TyphoonDefinition withClass:[Knight class] configuration:^(TyphoonDefinition *definition) {
        [definition injectProperty:@selector(quest) with:[self defaultQuest]];
    }];
}
```

<br/>

*NB: Some other DI containers incorrectly assume that all objects of a given type will be configured the same way, requiring a lot of configuration when this is not the case. Typhoon, on the other hand, makes this easy).*

<br/>
<br/>

###Injecting the Assembly

The assembly itself can be injected. This is useful in order to proceed from one object-graph to another, for example, loading a new view controller to proceed to from the existing one. 

```objective-c
- (id)rootController
{
    return [TyphoonDefinition withClass:[RootViewController class] configuration:^(TyphoonDefinition* definition)
    {
        [definition injectProperty:@selector(assembly)];
    }];
}
```

The assembly can be injected either by type, as shown above, or explicitly: 

```objective-c
[definition injectProperty:@selector(assembly) with:self];
```

. . similarly, the assembly can be injected into initializers, properties or methods. 

**see also:** <a href="http://www.typhoonframework.org/docs/latest/api/protocol_typhoon_component_factory_aware-p.html">TyphoonComponentFactoryAware</a>

#Configuration



**Examples:**

```objective-c

//A vanila case
[definition injectProperty:@selector(serviceUrl) withObjectInstance:[NSURL URLWithString:@"http://www.myapp.com/service"]]; 

//Look-up a value using a property placeholder configurer (see instructions in Config Managment & Testing)
[definition injectProperty:@selector(serviceUrl) withValueAsText:@"${client.serviceUrl}"]; 

//Use auto-boxing
[initializer injectWithObjectInstance:@(NSPrivateQueueConcurrencyType)]; 

//Inject a class
[initializer injectWithObjectInstance:[SomeClass class]]; 

//Inject a struct
[definition injectProperty:@selector(frame) withObjectInstance:[NSValue valueWithPointer:CGRectMake(10, 10, 100, 100]];
```
