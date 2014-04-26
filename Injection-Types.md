#Injecting other Components

Typhoon can be used for injecting built components, in the following two ways: 

### By Type

Injection can be done by matching the required-type. 

**see also:** [[Autowiring]]

### By Reference

Injection can be done by reference. This is useful in the common requirement you have multiple components matching the same class or protocol. The injection is done by referencing a method in the assembly. This allows you to easily change the name of components as your design evolves, without anything breaking. 

*NB: Some other DI containers incorrectly assume that all objects of a given type will be configured the same way, requiring a lot of configuration when this is not the case. Typhoon, on the other hand, makes this easy).*

#Injecting Objects by Value

Injecting other components is one half of assembling an application. The other is assembling simple objects and scalar values, in order to perform ***configuration***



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
