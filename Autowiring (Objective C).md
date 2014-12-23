##(Typhoon 3.0 Preview)

Typhoon is capable of performing [all kinds of injections](types of injections). This power and flexibility is invariably needed at certain points in the majority of apps. Often, however, all this is required is simple property injection. In these cases, auto-wiring can save time.  

Use Typhoon auto-injection to: 

* Avoid having to register a definition in an assembly (this is nice with [[Storyboards]])
* Inject built instances of a protocol declared in the assembly
* Inject built instances of a class declared in the assembly. 

###Import the TyphoonAutoInjection header

```Objective-C
//This is also included in the umbrella Typhoon.h
#import "TyphoonAutoInjection.h" 
```

###Auto-injecting Protocols

Note that we do not include the id type or brackets, (ie `id <ImageProvider>`) in the protocol name. This is implied:

```objective-c
@interface CollectOffersController : UIViewController 

@property(nonatomic, strong) InjectedProtocol(ImageProvider) imageProvider;

@end
```

##When to Use Auto-injection

* You'd like to save time. 
* You'd like to document a classes dependency information in its header file. 

##When Not To Use Auto-injection

Don't use auto-injection if: 

* You wish to avoid coupling your class to any Typhoon APIs, then define injections in a `TyphoonAssembly` instead. 
* You wish to document an applications assembly in a centralized fashion. 