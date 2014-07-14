[Types of Injections](Types of Injections) | [What can be Injected](What can be Injected) | [[Modules]] | [[Scopes]] | [Obtaining Built Components](Obtaining-Built-Components) | **Bootstrapping** | [Integration Testing](Integration Testing) 

#Anywhere 

```objc
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] initWithAssemblies:@[
    [MiddleAgesAssembly assembly]
]];

Knight* knight = [(MiddleAgesAssembly*) factory basicKnight];
```

#iOS 

The 'anywhere' process of bootstrapping Typhoon described above can be used in iOS applications. Alternatively, the following approach can be taken. 

##Edit Plist

Add Typhoon assemblies to your app's plist: 

