[Types of Injections](Types of Injections) | [What can be Injected](What can be Injected) | [Modularizing Assemblies](Modules) | [[Scopes]] | **Building an Assembly** | [Integration Testing](Integration Testing) 

#Building an assembly means: 

* Definitions are processed by Typhoon, and the relationships between objects described in your `TyphoonAssembly` classes are understood. 
* Any definitions with the `TyphoonScopeSingleton` are built. 
* Typhoon is ready to emit instances of other objects via either a `TyphoonComponentFactory` or by using one of your `TyphoonAssembly` interfaces. 

An assembly can be built by: 

* Declaring your `TyphoonAssembly` classes in your application's plist (iOS only) 
* Manually instantiation of a TyphoonComponentFactory anywhere within an app, command-line program or tests. 

<br/>

##Plist integration (fully Typhoon-powered apps). 

Tight integration is available for an app that is fully Typhoon-powered. This has the following advantages: 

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

<br/>
<br/>

##Manual Instantiation (cmd-line apps, librarires, tests, etc). 

Manual instantiation can be used anywhere a Typhoon assembly is required. 

```objc
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] 
    initWithAssemblies:@[
      [MiddleAgesAssembly assembly]
]];

Knight* knight = [(MiddleAgesAssembly*) factory basicKnight];
```




# Now built components can be obtained from Typhoon: 

* <a href="#using-the-assembly-interface-(default)">Using a TyphoonAssembly sub-class's interface</a> 
* <a href="#typhoonstoryboard">Using TyphoonStoryBoard</a> (iOS only)
* <a href="#instructing-typhoon-to-inject-a-pre-obtained-instance">Instructing Typhoon to inject a pre-built object</a>

#Using the assembly interface

Any of your assembly interfaces can pose in front of the TyphoonComponentFactory.  

* At *build-time* they return instances of `TyphoonDefinition`, a blue-print for assembly. 
* But at *run-time* after instantiating a TyphoonComponentFactory they will return built components! This provides the flexibility of the most powerful DI libraries, at the same time avoiding the need for "magic strings" or a custom DSL language. 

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



#TyphoonStoryboard 

By using plist integration as described above, along with a `UILaunchStoryboardName` and `UIMainStoryboardFile`, Typhoon will ensure that all Storyboards are an instance of `TyphoonStoryboard`. Use exactly as you would a normal Storyboard, with the added benefit that dependencies will  be injected according to the definitions in your TyphoonAssembly class(es). 

The TyphoonComponentFactory will be retained by the storyboard, and so persists throughout the life-cycle of your application. 

By default Typhoon will inject by matching the type of the UIViewController to a component in the assembly. Optionally, you can specify which definition should be used for each viewController using the 'typhoonKey' runtime attribute.  Example:

![TyphoonStoryBoard](http://www.typhoonframework.org/typhoon-storyboard.png) 

###Creating a new Storyboard Programmatically

```Objective-C
UIStoryboard *board = [TyphoonStoryboard storyboardWithName:@"AStoryBoardName" 
    factory:factory bundle:[NSBundle mainBundle]];
```

where 'factory' is obtained using the the approach described in <a href="https://github.com/typhoon-framework/Typhoon/wiki/Obtaining-Built-Components#proceeding-from-one-object-graph-to-another">proceeding from one object graph to another</a>

<br/>
<br/>

#Instructing Typhoon to Inject a Pre-obtained Instance

The container allows injecting properties on a pre-allocated object, using pre-defined configurations in an assembly. This is useful when an object is created by external library, such as Core Data or your network client, giving "rich" domain objects. 

```objective-c
Knight* knight = ...
[componentFactory inject:knight]; //Matches by type
[componentFactory inject:knight withDefinition:@selector(selectorInAssembly)];
```
<br/>
<br/>


