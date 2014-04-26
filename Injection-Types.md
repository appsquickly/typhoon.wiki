

##What can be injected? 

In the above examples, you saw some different styles of dependency injection. 

### By Type

Injection can be done by matching the required-type. (Guice-style). For these simple cases auto-wiring is also a good option: [[Autowiring]]

### By Reference

Injection can be done by reference. This is useful in the common requirement you have multiple components matching the same class or protocol. The injection is done by referencing a method in the assembly. This allows you to easily change the name of components as your design evolves, without anything breaking. 

### By Value

Injection can be done by value. 

* An object instance can be provided (with auto-boxing for primitives). 
* Alternatively, a text-representation can be provided. The container will look up the required class or primitive type and do a type conversion from the string-value at run-time. It's easy to register your own additional converters.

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
