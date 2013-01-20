* [Xml Assembly](Assembling-Components-in-XML) | * [Block Assembly](Assembling-Components-with-Blocks) | **Using assembled components** | [[Incorporating]] | [[Configuration-Management-&-Testing]] 

### Resolving by key

The container allows retrieving an instance with its key (if it has one). 

```objective-c
TyphoonComponentFactory componentFactory = [[TyphoonXmlComponentFactory alloc] initWithConfigFileName:@"MiddleAgesAssembly.xml"];

Knight* knight = [componentFactory objectForKey:@"knight"];
```

### Resolving by type

The container allows retrieving an instance with its type (either class or a conforming protocol). Note that 
multiple objects can match a given protocol and/or class.  

```objective-c
TyphoonComponentFactory componentFactory = [[TyphoonXmlComponentFactory alloc] initWithConfigFileName:@"MiddleAgesAssembly.xml"];

Knight* knight = [componentFactory componentForType:[Knight class];
id<Quest> quest = [componentFactory componentForType:@protocol(Quest)];
NSArray* quests = [componentFactory allComponentsForType:@protocol(Quest)];
```

### Making a component factory the default

You can set a component factory as the default factory, so that you can retrieve it for use later. For example, this can be useful when transitioning from one view to another. 

```objective-c
TyphoonComponentFactory componentFactory = [[TyphoonXmlComponentFactory alloc] initWithConfigFileName:@"MiddleAgesAssembly.xml"];

[componentFactory makeDefault];
```

Later use: 

```objective-c
UIViewController* controller = [[TyphoonComponentFactory defaultFactory] componentForType:[MyNextController class]];
//The controller has all of it's collaborators injected, according to it's definition. 
//Now do something with the controller. Eg push it to a navigation controller, transition with view, etc. 
```