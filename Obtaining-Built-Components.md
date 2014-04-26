[Assembling Components](Assembling Components with Blocks) | [What can be Injected](Injection-Types) | [[Modules]] | [[Scopes]] | **Obtaining-Built-Components** | [Integration Testing](Integration Testing) 

Built components can be obtained from Typhoon in the following ways: 

* Using a TyphoonAssembly sub-class's interface (default)
* Instructing Typhoon to inject a pre-built object
* Falling back to the TyphoonComponentFactory API
* Obtaining an instance of the ***defaultFactory*** (not recommended for normal use)

#Using the assembly interface

**When bootstrapping your application:**

```objective-c
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] initWithAssemblies:@[
        [MYAssembly assembly],
        [MYNetworkComponents assembly],
        [MYPersistenceComponents assembly]
    ]];

Knight* knight = [(MyAssembly*) factory basicKnight];
```

**From other classes to proceed from one object graph to another:**

```objective-c
SignUpViewController* controller = [_assembly signUpViewController];
//or perhaps with arguments
WelcomeViewController* welcomeViewController = [_assembly welcomeViewControllerWithUser:user];
```
<br/>
<br/>

#Instructing Typhoon to Inject a Pre-obtained Instance

The container allows injecting properties on a pre-allocated object, using pre-defined configurations in an assembly. This is useful when an object is created by external library. 

```objective-c
Knight* knight = ...
[componentFactory injectProperties:knight];
```
<br/>
<br/>

#Using the TyphoonComponentFactory API

Your assembly classes are actually posing in front of a TyphoonComponentFactory, using the dynamic nature of Objective-C / Aspect Oriented Programming. Its possible, though generally not necessary to fall back to the TyphoonComponentFactory API directly: 


### Resolving by key

The container allows retrieving an instance with its key (if it has one). 

```objective-c
TyphoonComponentFactory* componentFactory = (TyphoonComponentFactory*) assembly;
Knight* knight = [componentFactory objectForKey:@"knight"];
```
<br/>

### Resolving by type

The container allows retrieving an instance with its type (either class or a conforming protocol). Note that 
multiple objects can match a given protocol and/or class.  

```objective-c
TyphoonComponentFactory* componentFactory = (TyphoonComponentFactory*) assembly;
Knight* knight = [componentFactory componentForType:[Knight class];
id<Quest> quest = [componentFactory componentForType:@protocol(Quest)];
NSArray* quests = [componentFactory allComponentsForType:@protocol(Quest)];
```
<br/>
<br/>


#Making a component factory the default

Its possible to save a static instance of a TyphoonComponentFactory as the default (it can be cast to any assembly interface). This is useful when integrating Typhoon into legacy applications.  

```objective-c
    [componentFactory makeDefault];
```

**Warning:**

The defaultFactory feature is designed only to get access to Typhoon in legacy applications. It will create a global binding to Typhoon, and so has drawbacks.  If possible, you should **inject** an assembly interface, which will: 

* Create a loose coupling to the assembly - making it possible to inject another implementation. 
* Make your application not strongly bound to Typhoon. (You could provide your own implementation of an assembly, should you wish). 
