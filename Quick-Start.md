#Docs being updated for 2.0 release, please come back in an hour or two

Setting up a Dependency Injection container couldn't be more easy. 

First, create a sub-class of TyphoonAssembly as follows:


```objective-c
@interface MiddleAgesAssembly : TyphoonAssembly

- (id)basicKnight;

- (id)cavalryMan;

- (id)defaultQuest;

@end
```

Add the method names in the header. This will allow compile-time checking and IDE code-completion. Now simply define the components: 

<br/>

###Perform an Initializer Injection

```objective-c

- (id)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] initialization:^(TyphoonInitializer* initializer)
    {
        [definition useInitializer:@selector(initWithQuest:) parameters:^(TyphoonMethod *initializer) {
            //For more control, you can use injectParameterAtIndex or withName, but probably just. . . 
            [initializer injectWithDefinition:[self defaultQuest]];
            //. . . which means the order will follow that of the parameters in the selector. 
        }];
    }];
}

- (id)defaultQuest
{
    return [TyphoonDefinition withClass:[CampaignQuest class]];
}

```

###Resolve the component from the container as follows: 

```objective-c
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] initWithAssemblies:@[
    [MiddleAgesAssembly assembly]
]];
  
Knight* knight = [(MiddleAgesAssembly*) factory basicKnight]; //Code-completion + no 'magic strings'
```

<br/>

And we're done! 

<br/>

#User Guide

For more info. . . 

* [Assembling Components](Assembling-components-with-Blocks) 
* [[Autowiring]] 
* [Obtaining Built Components](Using-assembled-components) 
* [Installing](Installing) 
* [Configuration-Management-&-Testing](Configuration-Management-&-Testing) 

<br/>