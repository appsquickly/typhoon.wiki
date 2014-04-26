**Assembling Components** | [Injection Types](Injection-Types) | | [[Modules]] | [Obtaining Built Components](Using-assembled-components) | [Installing](Installing) | [Configuration-Management-&-Testing](Configuration-Management-&-Testing) 


# Docs are being edited for 2.0 release, please come back in an hour or two. 

###Initializer Injection

```objective-c

- (id)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] initialization:^(TyphoonInitializer* initializer)
    {
        [definition useInitializer:@selector(initWithQuest:) parameters:^(TyphoonMethod *initializer) {
            //For more control, you can use injectParameterAtIndex or withName, but probably just. . . 
            [initializer injectWithDefinition:[self defaultQuest]];
            //. . . which means the order will follow that of the parameters in the selector. 
        }];
    }];
}

- (id)defaultQuest
{
    return [TyphoonDefinition withClass:[CampaignQuest class]];
}

```
<br/>

###Property Injection

```objective-c
- (id)cavalryMan
{
    return [TyphoonDefinition withClass:[CavalryMan class] configuration:^(TyphoonDefinition *definition) {
        [definition injectProperty:@selector(quest) with:[self defaultQuest]];
        [definition injectProperty:@selector(damselsRescued) with:@(12)];
        definition.scope = TyphoonScopeSingleton;
    }];
}
```
<br/>

####Property injection call-backs: 

The container provides a way to invoke a method before or after property injection, to ensure that the instance is in the required state before receiving collaborating classes. 

For example, in the case of a RootViewController, you can assert that root controller's view is not nil, before injecting child view controllers. 

```objective-c
definition.beforeInjections = @selector(applyAppTheme)]; //Useful for 3rd party frameworks (otherwise just use init)
definition.afterInjections = @selector(checkStateAfterBuilt)];
```
<br/>


As an alternative to declaring the property injection methods in the assembly, if you're not worried about your class having a direct dependency on Typhoon, you can also do the following:

```objective-c
#import Typhoon.h

- (void)typhoonWillInject
{
}

- (void)typhoonDidInject
{
}
```
  
<br/>

###Method Injection

```objective-c
- (id)knightWithMethodInjection
{
    return [TyphoonDefinition withClass:[Knight class] configuration:^(TyphoonDefinition *definition) {
        [definition injectMethod:@selector(setQuest:andDamselsRescued:) parameters:^(TyphoonMethod *method) {
            [method injectParameterWith:[self defaultQuest]];
            [method injectParameterWith:@321];
        }];
    }];
}
```

<br/>


###Injection with Run-time Arguments

We can use the assembly interface to pass in run-time arguments, as follows: 

```objective-c
- (id)knightWithDamselsRescued:(NSNumber *)damselsRescued
{
    return [TyphoonDefinition withClass:[Knight class] configuration:^(TyphoonDefinition *definition) {
        [definition useInitializer:@selector(initWithDamselsRescued:foo:) parameters:^(TyphoonMethod *initializer) {
            [initializer injectParameterWith:damselsRescued];
            [initializer injectParameterWith:[self knightWithFoobarKnightWithDamselsRescued:damselsRescued]];
        }];
    }];
}
```

**See also:** [[Factory providers]]. As an alternative to using the assembly interface, Typhoon can create an implementation of a protocol that you define. 

<br/>

### Circular Dependencies

Sometimes you wish to define components that depend on each other. For example a ViewController that is injected with a view, and a View that is injected with the ViewController as a delegate. 

This is possible using property-style injection, but not for initializer injection. 

![Circular Dependencies](http://www.appsquick.ly/circular-deps.png)

<br/>
<br/>


####Setting the scope:

* The default scope is **TyphoonScopeObjectGraph** - a scope unique among DI containers. This scope is especially geared towards mobile and desktop applications. When a component is resolved, any dependencies with the object-graph will be treated as shared instances during resolution. Once resolution is complete they are not retained by the TyphoonComponentFactory. This allows instantiating an entire object graph for a use-case (say for a ViewController), and then discarding it when that use-case has completed. 
* **TyphoonScopePrototype** means that a new instance will always be created by Typhoon. 
* The **TyphoonScopeSingleton** scope means that Typhoon will retain the instance that exists for as long as the TyphoonComponentFactory exists. 
* **TyphoonScopeWeakSingleton** works the same as singleton, except that not components are currently using the singleton, it will be destroyed. A subsequent request will have it created again. 


```objective-c
- (id)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] initialization:^(TyphoonInitializer* initializer)
    {
        initializer.selector = @selector(initWithQuest:);
        [initializer injectWithDefinition:[self defaultQuest]];
    } properties:^(TyphoonDefinition* definition)
    {
        [definition setScope:TyphoonScopeSingleton];
    }];
}
```


<br/><br/>


<br/><br/>

##Creating a component that instantiates other components

Sometimes its necessary to have a component that creates other components. For example a legacy singleton that produces objects you'd like to inject into other classes in your app. 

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
        //Specify type, because Obj-c runtime doesn't provide type-introspection for initializers
        [initializer injectParameterNamed:@"specification" withValueAsText:@"blue" requiredTypeOrNil:[NSString class]]; 
    } properties:^(TyphoonDefinition* definition)
    {
        definition.factory = [self swordFactory];
    }];
}
```
