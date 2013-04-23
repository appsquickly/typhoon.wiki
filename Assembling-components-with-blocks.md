**Block Assembly** | [Xml Assembly](Assembling-Components-in-XML) | [[Autowiring]] | [[Using-assembled-components]] | [[Incorporating]] | [[Configuration-Management-&-Testing]] 

<br/>

If you're familiar with the popular Spring dependency injection container, available in Java, .Net and ActionScript, then you may want to <a href="https://github.com/jasperblues/Typhoon/wiki/Assembling-Components-in-XML">assemble components with XML</a>. On the other hand, if you're keen to take advantage of some of the nice late-binding features of Objective-C, then perhaps you prefer a block-based assembly with pure-code. 

####Using this approach allows:

All of the features provided with the XML-style assembly. This includes. 

* Components to be defined in any order. 
* Configuration management by injecting values from a configuration file at run-time. Values are converted to the required type for the class.  
* Multiple flavors of the same class or protocol. (Some other DI containers for Objective-C struggle with this). 
* Code-completion. 

**As well as the following:**

* Use categories to group related components together. 
* No need for string identifiers, so you get compile-time safety on component injections.  
* All of the code-completion provided by your IDE. 
* You can use the interface that you defined to declare components in order to resolve them at run-time. 


<br/>
![Typhoon-appcode](http://www.appsquick.ly/Typhoon-appcode.png)

<br/>
###Setting up a Dependency Injection Container

* First, create a sub-class of TyphoonAssembly as follows:

Add the method names in the header. This will allow compile-time checking and IDE code-completion, when injecting by reference or resolving components from the container.
 
```objective-c
@interface MiddleAgesAssembly : TyphoonAssembly

- (id)basicKnight;

- (id)cavalryMan;

- (id)defaultQuest;

@end
```


* Now simply define the components as follows.
<br/>
<br/>

###Injection can be done via an initializer

Notice how you get code-completion on the selector name, and components to be injected. So if you rename a class or method, those updates will show-up here too.  

```objective-c
- (id)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] initialization:^(TyphoonInitializer* initializer)
    {
        initializer.selector = @selector(initWithQuest:);
        //For more control, you can use injectParameterAtIndex or withName, but probably just. . . 
        [initializer injectWithDefinition:[self defaultQuest]];
        //. . . which means the order will follow that of the parameters in the selector. 
    }];
}

- (id)defaultQuest
{
    return [TyphoonDefinition withClass:[CampaignQuest class]];
}
```
<br/>

###Injection can be done via a property setter: 

* Properties can be injected by explicit reference, or by matching the required type. 

```objective-c
- (id)cavalryMan
{
    return [TyphoonDefinition withClass:[CavalryMan class] properties:^(TyphoonDefinition* definition)
    {
        [definition injectProperty:@selector(quest) withDefinition:[self defaultQuest]];
        //Inject by value, or use a property configurer to look this up from a config file. 
        [definition injectProperty:@selector(damselsRescued) withValueAsText:@"${damsels.rescued}"]; 
    }];
}
```

* Properties can be injected by value. The container will look up the required class or primitive type. It's easy to register your own additional converters.This makes it possible to have components configured for eg "Test" vs. "Production" scenarios and provides a good compromise between pure unit testing and integration testing.


<br/>

###Additional configuration (eg scope) can be added in the properties block:
```objective-c
- (id)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] initialization:^(TyphoonInitializer* initializer)
    {
        initializer.selector = @selector(initWithQuest:);
        [initializer injectWithDefinition:[self defaultQuest]];
    } properties:^(TyphoonDefinition* definition)
    {
        [definition setLifecycle:TyphoonComponentLifeCyclePrototype];
    }];
}
```
<br/><br/>
###Creating a component that instantiates other components

```objective-c
- (id)swordFactory
{
    return [TyphoonDefinition withClass:[SwordFactory class]];
}

- (id)blueSword
{
    return [TyphoonDefinition withClass:[Sword class] initialization:^(TyphoonInitializer* initializer)
    {
        initializer.selector = @selector(swordWithSpecification:);
        [initializer injectParameterNamed:@"specification" withValueAsText:@"blue" requiredTypeOrNil:[NSString class]];
    } properties:^(TyphoonDefinition* definition)
    {
        definition.factory = [self swordFactory];
    }];
}
```


<br/><br/>
Having defined components. . . 

##Instantiate a component factory: 

```objective-c
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] 
    initWithAssembly:[MiddleAgesAssembly assembly]];
```

The container will introspect on the definitions declared in the assembly and use the information to assemble singleton or prototype instances when required. 
<br/>

###Components can now be resolved in the following ways:

<br/>

**By using the interface from the assembly** 

You can use the interface from the assembly that was defined above to give compile-time checking on component names. For example, if you refactor the name of a component in the assembly, your IDE will also rename the use of the method during resolution. 

```objective-c
Knight* knight = [(MiddleAgesAssembly*) factory basicKnight];
```
Default factory returns type id, so there's no need to cast here:
```objective-c
MiddleAgesAssembly* assembly = [TyphoonComponentFactory defaultFactory];
Knight* knight = [assembly basicKnight];
```
<br/>
**By matching a single type or protocol:**
```objective-c
Knight* knight = [factory componentForType:[Knight class]];
```
<br/>
**Using the name in the assembly file: (Unless you specify another key explicitly)**
```objective-c
Knight* knight = [factory componentForKey:@"basicKnight"];
```
<br/>
See: [[Configuration-Management-&-Testing]] for examples of injecting values from a configuration file. 


[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/0e47e2f2028b2badfc88e13f95914938 "githalytics.com")](http://githalytics.com/jasperblues/Typhoon)