[Types of Injections](Types of Injections) | [What can be Injected](What can be Injected) | [[Modules]] | [[Scopes]] | **Obtaining-Built-Components** | [Integration Testing](Integration Testing) 

#First bootstrap Typhoon using either: 

* Manually instantiation of a TyphoonComponentFactory anywhere within an app, command-line program or tests. 
* Integration via your application's plist. 

##Manual Instantiation 

Manual instantiation works can be used anywhere a Typhoon assembly is required. 

```objc
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] initWithAssemblies:@[
    [MiddleAgesAssembly assembly]
]];

Knight* knight = [(MiddleAgesAssembly*) factory basicKnight];
```

##Plist integration 

Tighter integration is available for an app that is fully Typhoon-powered. For iOS, the following process has some advantages over the manual steps above. 

* Non-invasive : No references to Typhoon in your code-base, except for resolution of components via assembly interfaces. 
* Supports UIStateRestoration in storyboards. 

### Declare Typhoon Assemblies in App-info plist. 

![Edit Plist](https://raw.githubusercontent.com/typhoon-framework/Typhoon/gh-pages/bootstrap-ios.png) 

If you have a specific iPhone or iPad assembly, the following keys take precedence over 'TyphoonInitialAssemblies'

* TyphoonInitialAssemblies(iPhone) 
* TyphoonInitialAssemblies(iPad) 

### Define injections for App Delegate

```objc
- (AppDelegate *)appDelegate
{
    return [TyphoonDefinition withClass:[AppDelegate class] 
        configuration:^(TyphoonDefinition *definition)
        {
            [definition injectProperty:@selector(rootController)
                 with:[self rootController]];
        }];
}
```

# Now built components can be obtained from Typhoon: 

* <a href="#using-the-assembly-interface-(default)">Using a TyphoonAssembly sub-class's interface (default)</a> 
* <a href="#typhoonstoryboard">Using TyphoonStoryBoard</a> (iOS only)
* <a href="#using-the-typhooncomponentfactory-api">Falling back to the TyphoonComponentFactory API</a>
* <a href="#instructing-typhoon-to-inject-a-pre-obtained-instance">Instructing Typhoon to inject a pre-built object</a>
* <a href="#making-a-component-factory-the-default">Obtaining an instance of the ***defaultFactory*** (not recommended for normal use)</a>

#Using the assembly interface (default)

Thanks to the power of runtime message forwarding, any of your assembly interfaces can pose in front of the TyphoonComponentFactory.  

* At build-time they return instances of `TyphoonDefinition`, a blue-print for assembly. 
* At run-time we place the `TyphoonAssembly` interface in front of the `TyphoonComponentFactory` and it will return built components. This provides the flexibility of the most powerful DI libraries, at the same time avoiding the need for "magic strings" or a custom DSL language. 
* If you wish you can have your TyphoonAssembly implement a protocol, therefore you application will completely decoupled from Typhoon. 

**Example:**

```objective-c
TyphoonComponentFactory* factory = ...

Knight* knight = [(MyAssembly*) factory basicKnight];
//or this. . . 
MyAssembly* assembly = (MyAssembly) factory;
Knight* anotherKnight = [assembly basicKnight];
```

We can resolve further components from the factory above, however we'll typically proceed from one object graph to another, by injecting the assembly.

###Proceeding from one object graph to another:

By injecting an assembly on an object, we can proceed from one object-graph to another. 

In your TyphoonAssembly sub-class:

```objective-c
[definition injectProperty:@selector(assembly) with:self];
```

And now, somewhere in your app:

```objective-c
SignUpViewController* controller = [self.assembly signUpViewController];
//or perhaps with arguments
WelcomeViewController* welcomeViewController = [self.assembly welcomeViewControllerWithUser:user];
```

When you specify that one of your assemblies should be injected, we're actually injecting the TyphoonComponentFactory. As we've seen above, any of your TyphoonAssembly sub-classes can pose in front of the TyphoonComponentFactory, in order to make it easy to resolve components. 

**See also:**

* <a href="https://github.com/typhoon-framework/Typhoon/wiki/What%20can%20be%20Injected#injecting-the-assembly-itself">Injecting the assembly</a>
* <a href="https://github.com/typhoon-framework/Typhoon/wiki/Types%20of%20Injections#injection-with-run-time-arguments">Injections with runtime arguments</a>



<br/>
<br/>



#TyphoonStoryBoard

```objective-c
- (BOOL)application:(UIApplication *)application 
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    NSString *storyboardName = ...
    TyphoonComponentFactory *factory = ...

    TyphoonStoryboard *storyboard = [TyphoonStoryboard 
        storyboardWithName:storyboardName factory:factory bundle:nil];

    self.window = ...
    self.window.rootViewController = [storyboard instantiateInitialViewController];
    [self.window makeKeyAndVisible];

    return YES;
}
```
Now all your viewControllers will be injected with properties (and methods) automatically (depending on ViewController's class)

Optionally, you can specify which definition should be used for each viewController. For that, use 'typhoonKey' runtime attribute in storyboard. Otherwise the definition matching the controller class will be used. Example:

![TyphoonStoryBoard](http://www.typhoonframework.org/typhoon-storyboard.png) 

#Using the TyphoonComponentFactory API

Normally it should be enough to have your TyphoonAssembly class's interface pose in front of the TyphoonComponentFactory. Its also possible, to fall back to the TyphoonComponentFactory API directly: 


### Resolving by key

The container allows retrieving an instance with its key (if it has one). 

```objective-c
TyphoonComponentFactory* componentFactory = (TyphoonComponentFactory*) assembly;
Knight* knight = [componentFactory objectForKey:@"knight"];
```

**NB:** By default (this may change in future version of Typhoon), the key for a component matches the selector name in the assembly. However, we generally don't recommend relying strongly on string/key-based resolution. 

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



#Instructing Typhoon to Inject a Pre-obtained Instance

The container allows injecting properties on a pre-allocated object, using pre-defined configurations in an assembly. This is useful when an object is created by external library. 

```objective-c
Knight* knight = ...
[componentFactory inject:knight]; //Matches by type
[componentFactory inject:knight withDefinition:@selector(selectorInAssembly)];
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
