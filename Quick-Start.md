Setting up a Dependency Injection container couldn't be more easy. 

First, create a sub-class of TyphoonAssembly as follows:


```objective-c
@interface MiddleAgesAssembly : TyphoonAssembly

- (Knight*)basicKnight;

- (Knight*)cavalryMan;

- (id<Quest>)defaultQuest;

@end
```

Add the method names in the header. This will allow compile-time checking and IDE code-completion. Now simply define the components: 

<br/>

###Perform an Initializer Injection

```objective-c

- (Knight*)basicKnight
{
    return [TyphoonDefinition withClass:[Knight class] 
        configuration:^(TyphoonDefinition* definition)
    {
        [definition useInitializer:@selector(initWithQuest:) 
            parameters:^(TyphoonMethod *initializer) {

            //For more control, you can use injectParameter:with:, but probably just. . . 
            [initializer injectParameterWith:[self defaultQuest]];
            //. . . which means the order will follow that of the parameters in the selector. 
        }];
    }];
}

- (id<Quest>)defaultQuest
{
    return [TyphoonDefinition withClass:[CampaignQuest class]];
}

```

###Resolve the component from the container as follows: 

```objective-c
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] 
    initWithAssemblies:@[

    [MiddleAgesAssembly assembly]
]];
  
Knight* knight = [(MiddleAgesAssembly*) factory basicKnight]; //Code-completion + no 'magic strings'
```

<br/>

And we're done! 

<br/>

#User Guide

* [Types of Injections](Types of Injections) 
* [What can be Injected](What can be Injected)
* [[Modules]] 
* [[Scopes]] 
* [Obtaining Built Components](Obtaining-Built-Components) 
* [Integration Testing](Integration Testing) 

<br/>