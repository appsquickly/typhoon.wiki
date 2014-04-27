[Types of Injections](Types of Injections) | [What can be Injected](What can be Injected) | **Modules** | [[Scopes]] | [Obtaining Built Components](Obtaining-Built-Components) | [Integration Testing](Integration Testing) 

Typhoon allows you to group related components together under a TyphoonAssembly sub-class. This allows you provide a different assembly for different scenarios, for example one for deployment, and one for integration testing. 

###Why?

* An assembly can expose an interface containing the public component(s) to be produced. The internal details need not be exposed. 
* Its possible to sub-class and override one or two components in an existing assembly. This is useful for integration testing, in order to put the system in a state that is able to support a test scenario. **Example:** Patching out a user manager, to provide a pre-configured test user. **See also:** [[Integration Testing]]

###To modularize assemblies . . . 

We create an assembly that’s going to use the interface from another assembly

```objective-c
@interface UIAssembly : TyphoonAssembly

//Typhoon will fill these in at runtime
@property(nonatomic, strong, readonly) NetworkComponents* networkComponents;
@property(nonatomic, strong, readonly) PersistenceComponents* persistenceComponents;

- (id)rootViewController;

- (id)signUpViewController;

- (id)storeViewController;

@end
```
<br/>
Notice in the header how we provide the following: 

```objective-c
@property(nonatomic, strong, readonly) NetworkComponents* networkComponents;
@property(nonatomic, strong, readonly) PersistenceComponents* persistenceComponents;
```

. . . we can fill these in at runtime with any TyphoonAssembly that responds to the same messages - an alternative implementation or a sub-class. 

<br/>

```objective-c
@implementation UIAssembly


- (id)rootViewController
{
    return [TyphoonDefinition withClass:[RootViewController class] configuration:^(TyphoonDefinition* definition)
    {
        definition.scope = TyphoonScopeSingleton;
    }];
}


- (id)signUpViewController
{
    return [TyphoonDefinition withClass:[SignUpViewController class] configuration:^(TyphoonInitializer* initializer)
    {        
        [definition injectProperty:@selector(client) with:[_networkComponents signUpClient]];
    }];
}

- (id)storeViewController
{
    //etc. . . 
}

@end
```


###Define a collaborating assembly


```objective-c
@implementation NetworkComponents


- (id)signUpClient
{
    return [TyphoonDefinition withClass:[SignUpClientDefaultImpl class] configuration:^(TyphoonDefinition* definition)
    {
        definition.parent = [self abstractClient];
    }];
}

- (id)storeClient
{
    return [TyphoonDefinition withClass:[StoreClientDefaultImpl class] configuration:^(TyphoonDefinition* definition)
    {
        definition.parent = [self abstractClient];
        [definition injectProperty:@selector(storeDao) withDefinition:[_persistenceComponents storeDao]];
    }];
}


- (id)abstractClient
{
    return [TyphoonDefinition withClass:[ClientBase class] configuration:^(TyphoonDefinition* definition)
    {
        [definition injectProperty:@selector(serviceUrl) with:[NSURL URLWithString:@"https://service.company.net"]];
        [definition injectProperty:@selector(networkMonitor) with:([self internetMonitor])];
        [definition injectProperty:@selector(allowInvalidSSLCertificates) with:@(YES)];
        [definition injectProperty:@selector(logRequests) with:@(YES)];
        [definition injectProperty:@selector(logResponses) with:@(YES)];
    }];
}


- (id)networkMonitor
{
    return [TyphoonDefinition withClass:[Reachability class] initialization:^(TyphoonInitializer* initializer)
    {
        initializer.selector = @selector(reachabilityForInternetConnection);
    }];
}

@end
```

###Resolve the modules at runtime

We could provide a different realization of the NetworkComponents or PersistenceComponents when we assemble our application at runtime. 

```objective-c
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] initWithAssemblies:@[
        [UIAssembly assembly],
        [NetworkComponents assembly],
        [PersistenceComponents assembly]
    ]];
  
SignUpViewController* viewController = [(UIAssembly*) factory signUpViewController];
```

<br/>
<br/>

**See also:** The <a href="https://github.com/typhoon-framework/Typhoon-example">The Typhoon Sample Application</a> for an example showing the use of modularized assemblies. 

**See also:** <a href="http://www.typhoonframework.org/docs/latest/api/interface_typhoon_patcher.html">TyphoonPatcher</a>, as described in [[Integration Testing]] is another approach to swapping out components for another implementation. 

<br/>
<br/>