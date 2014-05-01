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

<br/>

All injections are defined within one or more TyphoonAssembly sub-classes.

```objective-c
@interface YourApplicationAssembly : TyphoonAssembly

- (id)firstComponent

- (id)anotherComponent;

//etc. . . 

@end
```

**Key concept:** At ***build-time*** an assembly returns definitions, however a ***run-time*** we'll use the same interface to return Typhoon-built components. 



#Initializer / Class Method Injection

*(John Reid of http://qualitycoding.org, and others sometimes call this 'constructor injection')*

```objective-c

- (id)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] configuration:^(TyphoonDefinition* definition)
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

Injections can be specified as arguments to an initializer, eg 'initWithQuest:' or class method, eg 'knightWithQuest:'. 

* Its possible to use an empty (no-args) creation method. Eg [Knight knight]
* If no initializer is specified, then [[alloc] init] is implied. 

Initializer injections can also be mixed with the kinds that follow. . . 

<br/>

#Property Injection

```objective-c
- (id)cavalryMan
{
    return [TyphoonDefinition withClass:[CavalryMan class] configuration:^(TyphoonDefinition *definition) {
        [definition injectProperty:@selector(quest) with:[self defaultQuest]];
        [definition injectProperty:@selector(damselsRescued) with:@(12)];
    }];
}
```
<br/>


#Method Injection

Besides properties, methods with one or more parameters can be injected. 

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

#Injection call-backs: 

Typhoon allows you to specify a method to be called before or after property or method injections. 

```objective-c
definition.beforeInjections = @selector(applyAppTheme)]; //Useful for 3rd party frameworks, otherwise just use init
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

And now pass the runtime arguments as follows: 

```objective-c
Knight* knight = [_assembly knightWithDamselsRescued:@(12)];
```

. . the static dependencies will be pre-wired. 

<br/>

Runtime arguments can even be propagated down through an object-graph or used with circular dependencies. Here's a more complex example: 

```
- (id)loyaltyManagementControllerWithAuthorizationKey:(NSString*)authorizationKey loyaltyAccounts:(NSArray*)loyaltyAccounts;
{
    return [TyphoonDefinition withClass:[LoyaltyManagementViewController class] configuration:^(TyphoonDefinition* definition)
    {
        [definition useInitializer:@selector(initWithAuthorizationKey:loyaltyClient:view:) parameters:^(TyphoonMethod* initializer)
        {
            [initializer injectParameterWith:authorizationKey];
            [initializer injectParameterWith:[_networkComponents loyaltyClient]];
            [initializer injectParameterWith:[self loyaltyManagementViewWithAuthorizationKey:authorizationKey
                loyaltyAccounts:loyaltyAccounts]];
        }];
        [definition injectProperty:@selector(assembly)];
        [definition injectProperty:@selector(title) with:@"Loyalty Accounts"];
    }];
}

- (id)loyaltyManagementViewWithAuthorizationKey:(NSString*)authorizationKey loyaltyAccounts:(NSArray*)loyaltyAccounts
{
    return [TyphoonDefinition withClass:[VBLoyaltyManagementView class] configuration:^(TyphoonDefinition* definition)
    {
        //The loyaltyAccounts parameter is propagated through the parent controller onto the view
        [definition injectMethod:@selector(setLoyaltyAccounts:) parameters:^(TyphoonMethod* method)
        {
            [method injectParameterWith:loyaltyAccounts];
        }];

        //The delegate is a circular dependency, passing the two parameters back. 
        [definition injectProperty:@selector(delegate)
            with:[self loyaltyManagementControllerWithAuthorizationKey:authorizationKey loyaltyAccounts:loyaltyAccounts]];
    }];
}
```

**See also:** [[Factory providers]]. As an alternative to using the assembly interface, Typhoon can create an implementation of a protocol that you define. 

<br/>

#Injecting Collections

Typhoon will inject collections - NSArray, NSSet, NSDictionary and their mutable counterparts using the following special treatment: 

* References to other TyphoonDefinitions are resolved to the built components. 
* References to the TyphoonAssembly or collaborating assemblies are resolved to the TyphoonComponentFactory (and any of your assembly interfaces can pose in front of this).  
* Everything else is passed through as is. 

Example: 

```objective-c
- (id)knightWithCollections
{
    return [TyphoonDefinition withClass:[CavalryMan class] configuration:^(TyphoonDefinition *definition) {

        [definition injectProperty:@selector(favoriteDamsels) with:@[
            @"Mary",
            @"Mary"
        ]];
        [definition injectProperty:@selector(friends) with:[NSSet setWithObjects:[self knight], [self anotherKnight], nil]];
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
- (id)swordFactory
{
    return [TyphoonDefinition withClass:[SwordFactory class]];
}

- (id)knightWithEquipment
{
    return [TyphoonDefinition withClass:[Knight class] configuration:^(TyphoonDefinition* definition)
    {
        [definition injectProperty:@selector(weapon) with:[[self swordFactory] property:@selector(blueSword)];
        [definition injectProperty:@selector(weapon) with:[[self swordFactory] keyPath:@"shop.dailySpecial"];
    }
}
```

We can also register in the assembly an object that is produced by another component. Example: 

```objective-c
- (id)swordFactory
{
    return [TyphoonDefinition withClass:[SwordFactory class]];
}

- (id)blueSword
{
    return [TyphoonDefinition withClass:[Sword class] configuration:^(TyphoonDefinition *definition) {
        [definition useInitializer:@selector(swordWithSpecification:) parameters:^(TyphoonMethod *initializer) {
            initializer.selector = @selector(swordWithSpecification:);
            [initializer injectParameter:@"specification" with:@"blue"];
        }];
        definition.factory = [self swordFactory];
    }];
}
```

<br/>

#Circular Dependencies

Sometimes you wish to define components that depend on each other. For example a ViewController that is injected with a view, and a View that is injected with the ViewController as a delegate. 

Typhoon supports circular dependencies in properties and methods. 


<br/>

