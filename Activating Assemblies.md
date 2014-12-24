##Before activation . . . 

* Assemblies return instances of `TyphoonDefinition`

##Activation is done by either . . .

* [[Plist Integration]]
* [[Manual Instantiation]]

##After activation . . . 

Assemblies return instances built according to the relationships, configuration and scopes that the assembly describes. 
 
**Example:**

```objective-c
TyphoonComponentFactory* factory = ...

Knight* knight = [(MyAssembly*) factory basicKnight];
//or this. . . 
MyAssembly* assembly = (MyAssembly) factory;
Knight* anotherKnight = [assembly basicKnight];
```

We can resolve further components from the factory above, however we'll typically proceed from one object graph to another, by injecting the assembly.

```objective-c
[definition injectProperty:@selector(assembly) with:self];
```

And now, somewhere in your app:

```objective-c
SignUpViewController* controller = [self.assembly signUpViewController];
//or perhaps with arguments
WelcomeViewController* welcomeViewController = [self.assembly welcomeViewControllerWithUser:user];
```

**See also:** [Typhoon Injects Itself](What can be Injected#injecting-typhoon-itself), [run-time arguments](Types of Injections#injection-with-run-time-arguments)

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


