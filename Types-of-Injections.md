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

Typhoon allows defining components with run-time arguments, in order to implement the factory pattern. 

The factory pattern is a common good practice to create objects that mix both dependencies and parametrization. Factories are also very suited to “hide” dependencies of the created objects, which the creator does not have to care about. Factories are usually a lot of boilerplate code, prone to tedious repetition and human error. By defining components that mix static dependencies and run-time arguments, Typhoon can create these factories for you. 

Here's a concrete example of when to use the factory pattern: Imagine having two view controllers with the following interfaces:

```objective-c
@interface FriendListViewController
- (instancetype)initWithUsersService:(UsersService *)usersService; // dependency
@end

@interface UserDetailsViewController
- (instancetype)initWithPhotoService:(PhotoService *)photoService // dependency
                                user:(User *)user;
@end
```

The FriendListViewController will show a list of users and the UserDetailsViewController will show the details (including a nice photo) for the user passed as an argument. 

From those two interfaces it is obvious that ParentViewController is missing a piece to create instances of ChildViewController: the dependency of PhotoService. One solution will be making the ParentViewController also depend on PhotoService, but that is an artificial dependency and presents a lot of problems, such as a "dependency explosion" - the early instantiation of all of PhotoService's dependencies, leading to excessive memory consumption, and so on. 

The best solution is to let ParentViewController use a factory that returns an instance of the ChildViewController for the required user. 

Run-time arguments allow defining a factory on the assembly interface. Here is an example: 

```objective-c
- (id)userDetailsControllerForUser:(User *)user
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

So having defined the UserDetailsViewControllerWith a runtime argument, we can now inject the assembly on the FriendListViewController as follows:

```objective-c
- (id)friendListController
{
    return [TyphoonDefinition withClass:[FriendListViewController class]   
        configuration:^(TyphoonDefinition *definition) {

        [definition injectProperty:@selector(assembly) with:self]; 
    }];
}
```


We can obtain a UserDetailsViewController with both the static and runtime dependencies as follows:

```objective-c
User* aUser = friendListController.selectedUser;
UserDetailsViewController* detailsController = [friendListController.assembly
    userDetailsControllerForUser:aUser];
```

<br/>

* If you wish to have a looser coupling to Typhoon, you can define a protocol that implements your factory method, and implement it by having the assembly conform to this protocol. 
* Runtime arguments can be <a href="Propagating runtime arguments#propagating-run-time-arguments-through-to-dependencies">propagated through to dependencies</a>.
* Runtime arguments can be used with <a href="Propagating runtime arguments#using-runtime-arguments-with-circular-dependencies">circular dependencies</a>. 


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
        [definition injectProperty:@selector(weapon) with:[[self swordFactory]
            property:@selector(blueSword)];
        [definition injectProperty:@selector(weapon) with:[[self swordFactory] 
            keyPath:@"shop.dailySpecial"];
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

- (id)appSettingsController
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

- (id)appSettingsView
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

