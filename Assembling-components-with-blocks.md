<br/>
___(More examples will be added to this section over the coming days)___

If you're familiar with the popular Spring dependency injection container, available in Java, .Net and ActionScript, then you'll likely want to <a href="https://github.com/jasperblues/spring-objective-c/wiki/Assembling-Components-in-XML">assemble components with XML</a>. On the other hand, if you like to be closer to the bare metal, then perhaps you prefer a block-based assembly with pure-code. Using this approach still allows components to be defined in any order, as well as configuration with a SpringPropertyPlaceHolderConfigurer, so it is a matter of preference.

<br/>
###Creating a component factory

First, create a component factory as follows. 

```objective-c
SpringComponentFactory _componentFactory = [[SpringComponentFactory alloc] init];
```
<br/>

###Define keys as you go
AppCode allows you to highlight an inline NSString, and extract a constant for it (with my keyboard mapping it is Ctrl+Alt+C). 

```objective-c
static NSString * const DEFAULT_QUEST = @"quest";
```

<br/>
Here's an example of wiring an initializer parameter by reference.

###Initializer dependencies, wired by reference
```objective-c
[_componentFactory register:[SpringComponentDefinition definitionWithClass:[Knight class]
        initializer:^(SpringComponentInitializer* initializer)
        {
            initializer.selector = @selector(initWithQuest:);
            [initializer injectParameterAtIndex:0 withReference:DEFAULT_QUEST];
        }]];

[_componentFactory register:[SpringComponentDefinition definitionWithClass:[CampaignQuest class] key:DEFAULT_QUEST]];

Knight* knight = [_componentFactory componentForType:[Knight class]]; //Has quest injected
```

###Initializer dependencies, wired by value

Works, docs coming in next 48 hours.

###Property dependencies, wired by type

Works, docs coming in next 48 hours.

###Property dependencies, wired by reference

Works, docs coming in next 48 hours.

###Property dependencies, wired by value

Works, docs coming in next 48 hours.