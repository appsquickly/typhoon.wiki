**Block Assembly** | [Xml Assembly](Assembling-Components-in-XML) | [[Autowiring]] | [[Using-assembled-components]] | [[Incorporating]] | [[Configuration-Management-&-Testing]] 

#Setting up a Dependency Injection Container

![Typhoon-appcode](http://www.appsquick.ly/Typhoon-appcode.png)

First, create a sub-class of TyphoonAssembly as follows:

<br/>

 ```objective-c
@interface MiddleAgesAssembly : TyphoonAssembly

- (id)basicKnight;

- (id)cavalryMan;

- (id)defaultQuest;

@end
```

Add the method names in the header. This will allow compile-time checking and IDE code-completion, when injecting by reference or resolving components from the container.

. . . Now simply define the components: 

<br/>
<br/>

##Injection can be done via an initializer

Notice how you get code-completion on the selector name, and components to be injected. So if you rename a class or method, those updates will show-up here too.  

```objective-c
- (id)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] initialization:^(TyphoonInitializer* initializer)
    {
        initializer.selector = @selector(initWithQuest:);
        //For more control, you can use injectParameterAtIndex or withName, but probably just. . . 
        [initializer injectWithDefinition:[self defaultQuest]];
        //. . . which means the order will follow that of the parameters in the selector. 
    }];
}

- (id)defaultQuest
{
    return [TyphoonDefinition withClass:[CampaignQuest class]];
}
```