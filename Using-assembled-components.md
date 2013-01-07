[[Assembling Components]] | **Using assembled components** | [[Incorporating]] 

```objective-c
SpringComponentFactory componentFactory = [[SpringXmlComponentFactory alloc] 
    initWithConfigFileName:@"MiddleAgesAssembly.xml"];
Knight* knight = [_componentFactory objectForKey:@"knight"];

//This has been injected by reference
id<Quest> quest = knight.quest; 

//This has been injected by value. The container takes care of type conversion. 
NSUInteger damselsRescued = knight.damselsRescued

//This class conforms to <SpringPropertyInjectionDelegate> which has callbacks that get triggered before 
//and after properties are injected.
Knight* anotherKnight = [_componentFactory objectForKey:@"anotherKnight"];


```
