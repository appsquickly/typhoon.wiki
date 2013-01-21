[Xml Assembly](Assembling-Components-in-XML) | **Block Assembly** | [[Using-assembled-components]] | [[Incorporating]] | [[Configuration-Management-&-Testing]] 

<br/>
___(More examples will be added to this section over the coming days)___

If you're familiar with the popular Spring dependency injection container, available in Java, .Net and ActionScript, then you may want to <a href="https://github.com/jasperblues/Typhoon/wiki/Assembling-Components-in-XML">assemble components with XML</a>. On the other hand, if you with to take advantage of some of the nice late-binding features of Objective-C, then perhaps you prefer a block-based assembly with pure-code. 

####Using this approach allows:

* Components to be defined in any order. 
* Configuration management by injecting values from a configuration file at run-time. Values are converted to the required type for the class.  
* Multiple flavors of the same class or protocol. (Some other DI containers for Objective-C struggle with this). 
* Code-completion. 
* No need for string identifiers, so you get compile-time safety on component injections.  
* Use categories to group related components together. 

<br/>
###Creating a component factory

First, create a sub-class of TyphoonAssembly as follows:

If you wish to use categories to group related components, add the method names in the header. This will allow IDE code-completion, when injecting by reference. 
```objective-c
@interface MiddleAgesAssembly : TyphoonAssembly

- (id)basicKnight;

- (id)defaultQuest;

@end
```


Now simply define the components as follows. 

```objective-c
@implementation MiddleAgesAssembly

- (id)basicKnight
{
    return [TyphoonComponentDefinition withClass:[Knight class] initialization:^(TyphoonComponentInitializer* initializer)
    {
        initializer.selector = @selector(initWithQuest:);
        [initializer injectParameterAtIndex:0 withDefinition:[self defaultQuest]];
    }];
}

- (id)defaultQuest
{
    return [TyphoonComponentDefinition withClass:[CampaignQuest class]];
}

@end
```
<br/>

####Instantiate a component factory: 

```objective-c
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] initWithAssembly:[MiddleAgesAssembly assembly]];
```

The container will introspect on the definitions declared in the assembly and use the information to assemble singleton or prototype instances when required. 
<br/>

###Components can be resolved by type, or by using the selector name from the assembly. 

<br/>
**Using the selector name in the assembly file: (Unless you specify another key explicitly)**
```objective-c
Knight* knight = [factory componentForKey:@"basicKnight"];
```
<br/>
**By matching a single type or protocol:**
```objective-c
Knight* knight = [factory componentForType:[Knight class]];
```

<br/>
**Coming soon!!!!!!!!!** (as-in next day or two). 

You can use the interface from the assembly that was defined above to give compile-time checking on component resolution. ie - resolve components using the selectors on the assembly. 
```objective-c
MiddleAgesAssembly* assembly = (MiddleAgesAssembly*) factory; 
Knight* knight = [assembly basicKnight];
```