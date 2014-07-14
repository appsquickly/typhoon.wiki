[Types of Injections](Types of Injections) | [What can be Injected](What can be Injected) | [[Modules]] | [[Scopes]] | [Obtaining Built Components](Obtaining-Built-Components) | **Bootstrapping** | [Integration Testing](Integration Testing) 

#Manual Instantiation 

Manual instantiation works can be used anywhere a Typhoon assembly is required. 

```objc
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] initWithAssemblies:@[
    [MiddleAgesAssembly assembly]
]];

Knight* knight = [(MiddleAgesAssembly*) factory basicKnight];
```

#Plist integration 

Tighter integration is available for an app that is fully Typhoon-powered. For iOS, the following process has some advantages over the manual steps above. 

* Non-invasive : No references to Typhoon in your code-base, except for resolution of components via assembly interfaces. 
* Supports UIStateRestoration in storyboards. 

### Declare Typhoon Assemblies in App-info plist. 

![Edit Plist](https://raw.githubusercontent.com/typhoon-framework/Typhoon/gh-pages/bootstrap-ios.png) 

The following plist keys are supported: 

* TyphoonInitialAssemblies 
* TyphoonInitialAssemblies(iPhone) : Takes precedence over TyphoonInitialAssemblies
* TyphoonInitialAssemblies(iPad) : Takes precedence over TyphoonInitialAssemblies


### Define injections for App Delegate

```objc
- (AppDelegate *)appDelegate
{
    return [TyphoonDefinition withClass:[AppDelegate class] configuration:^(TyphoonDefinition *definition)
        {
            [definition injectProperty:@selector(rootController) with:[self rootController]];
        }];
}
```



