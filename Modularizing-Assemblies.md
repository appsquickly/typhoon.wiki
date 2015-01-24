Typhoon allows you to group related components together under a TyphoonAssembly sub-class. This allows you provide a different assembly for different scenarios, for example one for deployment, and one for integration testing. 

###Why?

* Keep things organized and group related parts of an application assembly. 
* Expose an interface containing the public component(s) to be produced. The internal details need not be exposed. 
* Allow plugging in different implementations of an assembly when [activating](Activating assemblies).

###To modularize assemblies . . . 

We create an assembly that’s going to use the interface from another assembly

```objective-c
@interface UIAssembly : TyphoonAssembly

//Tells Typhoon that this assembly will consume dependencies produced by another assembly
@property(nonatomic, strong, readonly) NetworkComponents* networkComponents;
@property(nonatomic, strong, readonly) PersistenceComponents* persistenceComponents;

//Things this assembly will build using local or other assembly produced instances 
- (RootViewController *)rootViewController;

- (SignUpViewController *)signUpViewController;

- (StoreViewController *)storeViewController;

@end
```
<br/>


```objective-c
@implementation UIAssembly

//Depends on something from another assembly
- (SignUpViewController *)signUpViewController
{
    return [TyphoonDefinition withClass:[SignUpViewController class] 
        configuration:^(TyphoonInitializer* initializer)
    {        
        [definition injectProperty:@selector(client) 
            with:[_networkComponents httpClient]];
    }];
}

@end
```


###Define another assembly


```objective-c
@implementation NetworkComponents


- (id<SignUpClient>)httpClient
{
    return [TyphoonDefinition withClass:[HttpClient class] 
        configuration:^(TyphoonDefinition* definition)
    {
        //etc. . . 
    }];
}


@end
```

###Activating

We can provide a different realization of the NetworkComponents or PersistenceComponents when [activating the assembly](Activating Assemblies) as long as the objects they build conform to the same class or protocol. 

```objective-c
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] 
    initWithAssemblies:@[
        [UIAssembly assembly],
        [TestNetworkComponents assembly],
        [PersistenceComponents assembly]
    ]];
  
SignUpViewController* viewController = [(UIAssembly*) factory signUpViewController];
```

<br/>
<br/>

##Layered architecture

Modules can really help to promote a neat, robust architecture. But without a little discipline its still easy to get things messed up. Try to avoid heavy coupling between your modules. A good rule-of-thumb is to aim for a layered architecture, as shown below. We have infrastructure components at the bottom, with increasing levels of abstraction until we reach our top-level application assembly. Visibility between the layers can point downwards, preferably to the layer immediately below, but should not point upwards. 

![Typhoon](http://www.typhoonframework.org/modules3.svg)

<br/>

**See also:** The <a href="https://github.com/typhoon-framework/Typhoon-example">The Typhoon Sample Application</a> for an example showing the use of modularized assemblies. 

**See also:** <a href="http://www.typhoonframework.org/docs/latest/api/interface_typhoon_patcher.html">TyphoonPatcher</a>, as described in [[Integration Testing]] is another approach to swapping out components for another implementation. 

<br/>
<br/>