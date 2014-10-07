**Types of Injections** | [What can be Injected](What can be Injected) | [[Modules]] | [[Scopes]] | [Obtaining Built Components](Obtaining-Built-Components) | [Integration Testing](Integration Testing) 

<br/>

**In this section. . .**

* <a href="#initializer--class-method-injection">Initializer / Class Method Injection</a>
* <a href="#property-injection">Property Injection</a>
* <a href="#method-injection">Method Injection</a>
* <a href="#injection-call-backs">Injection call-backs</a>
* <a href="#injection-with-run-time-arguments">Injections with run-time arguments</a>
* <a href="#injecting-collections">Injecting collections</a>
* <a href="#injecting-objects-produced-by-other-components">Injecting objects produced by other components</a>
* <a href="#circular-dependencies">Circular dependencies</a>
* <a href="#abstract-and-base-definitions">Abstract and Base Definitions</a>

<br/>

All injections are defined within one or more TyphoonAssembly sub-classes.

```objective-c
@interface YourApplicationAssembly : TyphoonAssembly

- (Knight *)firstComponent

- (id<Quest>)anotherComponent;

//etc. . . 

@end
```

**Key concept:** At ***build-time*** an assembly returns definitions, however at ***run-time*** we'll use the same interface to return Typhoon-built components. 



#Initializer / Class Method Injection

*(John Reid of http://qualitycoding.org, and others sometimes call this 'constructor injection')*

```objective-c

- (Knight *)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] 
        configuration:^(TyphoonDefinition* definition) {

        [definition useInitializer:@selector(initWithQuest:) 
            parameters:^(TyphoonMethod *initializer) {

            //For more control, you can use injectParameterAtIndex or withName
            //but probably just. . . 
            [initializer injectParameterWith:[self defaultQuest]];
            //. . . which means the order will follow that of the parameters in
            //the selector. 
        }];
    }];
}

- (id<Quest>)defaultQuest
{
    return [TyphoonDefinition withClass:[CampaignQuest class]];
}

```

Injections can be specified as arguments to an initializer, eg 'initWithQuest:' or class method, eg 'knightWithQuest:'. 

* Its possible to use an empty (no-args) creation method. Eg [Knight knight]
* If no initializer is specified, then [[alloc] init] is implied. 

Initializer injections can also be mixed with the kinds that follow. . . 

<br/>

#Property Injection

```objective-c
- (Knight *)cavalryMan
{
    return [TyphoonDefinition withClass:[CavalryMan class] 
        configuration:^(TyphoonDefinition *definition) {

        [definition injectProperty:@selector(quest) with:[self defaultQuest]];
        [definition injectProperty:@selector(damselsRescued) with:@(12)];
    }];
}
```
<br/>


#Method Injection

Besides properties, methods with one or more parameters can be injected. 

```objective-c
- (Knight *)knightWithMethodInjection
{
    return [TyphoonDefinition withClass:[Knight class] 
        configuration:^(TyphoonDefinition *definition) {
        [definition injectMethod:@selector(setQuest:andDamselsRescued:) 
            parameters:^(TyphoonMethod *method) {

            [method injectParameterWith:[self defaultQuest]];
            [method injectParameterWith:@321];
        }];
    }];
}
```
<br/>

#Injection call-backs: 

Typhoon allows you to specify a method to be called before or after property or method injections. 

```objective-c

//Useful for 3rd party frameworks, otherwise just use init
definition.beforeInjections = @selector(applyAppTheme)]; 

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



#Injection with Run-time Arguments

Run-time arguments allow defining a factory on the assembly interface. Here is an example: 

```objective-c
- (UserDetailsController *)userDetailsControllerForUser:(User *)user
{
    return [TyphoonDefinition withClass:[UserDetailsViewController class]   
        configuration:^(TyphoonDefinition *definition) {

        [definition useInitializer:@selector(initWithPhotoService:user) 
            parameters:^(TyphoonMethod *initializer) {

            [initializer injectParameterWith:[self photoService];
            [initializer injectParameterWith:user];
        }];
    }];
}
```

We can obtain a UserDetailsViewController with both the static and runtime dependencies as follows:

```objective-c
User* aUser = self.selectedUser;
UserDetailsViewController* detailsController = 
    [assembly userDetailsControllerForUser:aUser];
```

<br/>

* [When to use runtime arguments](When-to-use-runtime-arguments).
* Runtime arguments can be <a href="Propagating runtime arguments#propagating-run-time-arguments-through-to-dependencies">propagated through to dependencies</a>.
* Runtime arguments can be used with <a href="Propagating runtime arguments#using-runtime-arguments-with-circular-dependencies">circular dependencies</a>. 
* Runtime arguments can be [[backed by a factory protocol]].


**Limitations:** 

* Run-time arguments must always be an object. Primitives are not possible, however they can be [wrapped into NSValue](wrap primitive values into NSValue).
* Run-time arguments must be passed in to your definitions exactly as-is. Its not possible to manipulate the argument by calling any methods on it. 

<br/>


#Injecting Collections

Typhoon will inject collections - NSArray, NSSet, NSDictionary and their mutable counterparts using the following special treatment: 

* References to other TyphoonDefinitions are resolved to the built components. 
* References to the TyphoonAssembly or collaborating assemblies are resolved to the TyphoonComponentFactory (and any of your assembly interfaces can pose in front of this).  
* Everything else is passed through as is. 

Example: 

```objective-c
- (Knight *)knightWithCollections
{
    return [TyphoonDefinition withClass:[CavalryMan class] 
        configuration:^(TyphoonDefinition *definition) {

        [definition injectProperty:@selector(favoriteDamsels) with:@[
            @"Mary",
            @"Mary"
        ]];
        [definition injectProperty:@selector(friends) with:
            [NSSet setWithObjects:[self knight], [self anotherKnight], nil]];

        [definition injectProperty:@selector(friendsDictionary) with:@{
            @"knight" : [self knight],
            @"anotherKnight" : [self anotherKnight]
        }];
    }];
}
```

#Injecting objects produced by other components

Sometimes its necessary to have a component that creates other components. For example a legacy singleton that produces objects you'd like to inject into other classes in your app. 

```objective-c

//Here we have to return the type id
- (id)swordFactory
{
    return [TyphoonDefinition withClass:[SwordFactory class]];
}

- (Knight *)knightWithEquipment
{
    return [TyphoonDefinition withClass:[Knight class] configuration:^(TyphoonDefinition* definition)
    {
        [definition injectProperty:@selector(weapon) with:[[self swordFactory]
            property:@selector(blueSword)];
        [definition injectProperty:@selector(weapon) with:[[self swordFactory] 
            keyPath:@"shop.dailySpecial"];
    }
}
```
**NB:** To inject a property produced by another component, the producing component is returned as type `id`, so that we can invoke the `property` or `keypath` methods of `TyphoonDefinition`. A future version of Typhoon will allow simply `with:producingComponent.propertyName`. 

We can also register in the assembly an object that is produced by another component. Example: 

```objective-c
- (SwordFactory *)swordFactory
{
    return [TyphoonDefinition withClass:[SwordFactory class]];
}

- (Sword *)blueSword
{
    return [TyphoonDefinition withFactory:[self swordFactory] 
        selector:@selector(swordWithSpecification:) 
        parameters:^(TyphoonMethod *factoryMethod) {

            [factoryMethod injectParameterWith:@"blue"];
        }];
}

```

<br/>

#Circular Dependencies

Sometimes you wish to define components that depend on each other. For example a ViewController that is injected with a view, and a View that is injected with the ViewController as a delegate. 

Typhoon supports circular dependencies in properties and methods. 

```objective-c

- (SettingsController *)appSettingsController
{
    return [TyphoonDefinition withClass:[AppSettingsController class] 
        configuration:^(TyphoonDefinition* definition)

    {
        [definition useInitializer:@selector(initWithSoundManager:settingsView:) 
            parameters:^(TyphoonMethod* initializer)
        {
            [initializer injectParameterWith:[_kernel soundManager]];
            [initializer injectParameterWith:[self appSettingsView]];
        }];
        [definition injectProperty:@selector(title) with:@"Settings"];
    }];
}

- (SettingsView *)appSettingsView
{
    return [TyphoonDefinition withClass:[AppSettingsView class] 
        configuration:^(TyphoonDefinition* definition)
    {
        [definition injectProperty:@selector(delegate) with:
            [self appSettingsController]];
    }];
}
```

<br/>

#Abstract and Base Definitions

If you wish to encapsulate configuration that will be shared among a number of derived components, you can do so as follows. 

**Define the base definition:**

```objective-c
- (ClientBase *)abstractClient
{
    return [TyphoonDefinition withClass:[ClientBase class] configuration:^(TyphoonDefinition* definition)
    {
        [definition injectProperty:@selector(serviceUrl) with:[
            NSURL URLWithString:@"https://zaps.com/serviceRequest"]];
        [definition injectProperty:@selector(networkMonitor) with:([self internetMonitor])];
        [definition injectProperty:@selector(allowInvalidSSLCertificates) with:@(YES)];
        [definition injectProperty:@selector(logRequests) with:@(YES)];
        [definition injectProperty:@selector(logResponses) with:@(YES)];
    }];
}
```

**And now derive from it as follows:**

```objective-c

- (StoreClient *)storeClient
{
    return [TyphoonDefinition withClass:[StoreClient class] configuration:^(TyphoonDefinition* definition)
    {
        definition.scope = TyphoonScopeWeakSingleton;
        definition.parent = [self abstractClient];

        //More config specific to the sub-class. 
        [definition injectProperty:@selector(registered) with:@(NO)];
    }];
}

```