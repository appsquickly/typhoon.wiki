[[Assembling Components]] | **Using assembled components** | [[Incorporating]] 

### Resolving by key

The container allows retrieving an instance with its key (if it has one). 

```objective-c
SpringComponentFactory componentFactory = [[SpringXmlComponentFactory alloc] initWithConfigFileName:@"MiddleAgesAssembly.xml"];

Knight* knight = [componentFactory objectForKey:@"knight"];
```

### Resolving by type

The container allows retrieving an instance with its type (either class or a conforming protocol). Note that 
multiple objects can match a given protocol and/or class.  

```objective-c
SpringComponentFactory componentFactory = [[SpringXmlComponentFactory alloc] 
    initWithConfigFileName:@"MiddleAgesAssembly.xml"];

Knight* knight = [componentFactory componentForType:[Knight class];
id<Quest> quest = [componentFactory componentForType:@protocol(Quest)];
NSArray* quests = [componentFactory allComponentsForType:@protocol(Quest)];
```
