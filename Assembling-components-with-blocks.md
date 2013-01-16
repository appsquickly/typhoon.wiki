<br/>
(More examples will be added to this section over the coming days)

If you prefer a block-based assembly. Using this approach still allows components to be defined in any order, as well as configuration with a SpringPropertyPlaceHolderConfigurer, so it is a matter of preference.

<br/>
###Creating a component factory

First, create a component factory as follows. 

```objective-c
SpringComponentFactory _componentFactory = [[SpringComponentFactory alloc] init];
```
<br/>

###Initializer dependencies, wired by reference
```objective-c
[_componentFactory register:[SpringComponentDefinition definitionWithClass:[Knight class]
        initializer:^(SpringComponentInitializer* initializer)
        {
            initializer.selector = @selector(initWithQuest:);
            [initializer injectParameterAtIndex:0 withReference:@"quest"];
        }]];

[_componentFactory register:[SpringComponentDefinition definitionWithClass:[CampaignQuest class] key:@"quest"]];

Knight* knight = [_componentFactory componentForType:[Knight class]]; //Has quest injected
```