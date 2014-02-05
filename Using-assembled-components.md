[Block Assembly](Assembling-Components-with-Blocks) | [Xml Assembly](Assembling-Components-in-XML) | [[Autowiring]] | **Using assembled components** | [[Incorporating]] | [[Configuration-Management-&-Testing]] 

### Xml Factory

z

```objective-c
TyphoonComponentFactory componentFactory = [[TyphoonXmlComponentFactory alloc]
    initWithConfigFileName:@"MiddleAgesAssembly.xml"];
```


### Block Factory
```objective-c
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] 
    initWithAssembly:[MiddleAgesAssembly assembly]];
```

<br/>
### Resolving by key

The container allows retrieving an instance with its key (if it has one). 

```objective-c
Knight* knight = [componentFactory objectForKey:@"knight"];
```
<br/>
### Resolving by type

The container allows retrieving an instance with its type (either class or a conforming protocol). Note that 
multiple objects can match a given protocol and/or class.  

```objective-c
Knight* knight = [componentFactory componentForType:[Knight class];
id<Quest> quest = [componentFactory componentForType:@protocol(Quest)];
NSArray* quests = [componentFactory allComponentsForType:@protocol(Quest)];
```
<br/>
<br/>

### Injecting properties on pre-allocated objects

The container allows injecting properties on a pre-allocated object. This is useful when an object is created by external library code.

```objective-c
Knight* knight = ...
[componentFactory injectProperties:knight];
```
<br/>
<br/>

### Making a component factory the default

You can set a component factory as the default factory, so that you can retrieve it for use later. For example, this can be useful when transitioning from one view to another (similar to StoryBoards). 

```objective-c
    [componentFactory makeDefault];
```

**Later use:**

```objective-c
UIViewController* controller = [[TyphoonComponentFactory defaultFactory] componentForType:[MyNextController class]];
//The controller has all of it's collaborators injected, according to it's definition. 
//Now do something with the controller. Eg push it to a navigation controller, transition with view, etc. 
```

<br/>
###Using the Assembly Interface (block-style only)

```objective-c
Knight* knight = [(MiddleAgesAssembly*) factory basicKnight];

MiddleAgesAssembly* assembly = [TyphoonAssembly defaultAssembly];
Knight* knight = [assembly basicKnight];
```

[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/0e47e2f2028b2badfc88e13f95914938 "githalytics.com")](http://githalytics.com/jasperblues/Typhoon)