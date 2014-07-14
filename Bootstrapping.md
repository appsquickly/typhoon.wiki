[Types of Injections](Types of Injections) | [What can be Injected](What can be Injected) | [[Modules]] | [[Scopes]] | [Obtaining Built Components](Obtaining-Built-Components) | **Bootstrapping** | [Integration Testing](Integration Testing) 

#Anywhere 

```objc
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] initWithAssemblies:@[
    [MiddleAgesAssembly assembly]
]];

Knight* knight = [(MiddleAgesAssembly*) factory basicKnight];
```

#iOS 

For iOS, the following process has some advantages over the 'anywhere' process: 

* Seamless integration to app delegate. 
* Supports UIStateRestoration in storyboards. 

### Declare Typhoon Assemblies in App-info plist. 

![Edit Plist](https://raw.githubusercontent.com/typhoon-framework/Typhoon/gh-pages/bootstrap-ios.png) 



