Setting up a Dependency Injection container couldn't be more easy. 

First, create a sub-class of TyphoonAssembly:


```objective-c
@interface MiddleAgesAssembly : TyphoonAssembly

- (Knight*)basicKnight;

- (Knight*)cavalryMan;

- (id<Quest>)defaultQuest;

@end
```

Add the method names in the header. This will allow compile-time checking and IDE code-completion. Now simply define instances to be built: 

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

            [initializer injectParameterWith:[self defaultQuest]];

        }];
    }];
}

- (id<Quest>)defaultQuest
{
    return [TyphoonDefinition withClass:[CampaignQuest class]];
}

```

###Obtain built instances from the container as follows: 

```objective-c

MiddleAgesAssembly *assembly = [MiddleAgesAssembly assembly];
[[TyphoonAssemblyActivator withAssemblies:@[assembly]] activate];
Knight* knight = [assembly basicKnight]; 
```

<br/>

And we're done! 

<br/>

* We can proceed from one object graph to another, <a href="https://github.com/typhoon-framework/Typhoon/wiki/What%20can%20be%20Injected#injecting-the-assembly-itself">by injecting the assembly.</a>
* For fully Typhoon-powered apps we can bootstrap using <a href="https://github.com/typhoon-framework/Typhoon/wiki/Obtaining-Built-Components#plist-integration">plist integration</a>. This gives AppDelegate injection and tight Storyboard integration, including the use of [Auto-injection|[Auto-injection (Objective-C)]] macros on view controllers.  



<br/>

Key Concept: Before [activation](Activating-Assemblies) each method returns in a TyphoonAssembly returns a TyphoonDefinition. After activation we'll use the same interface to return built instances. Since the main use for your assembly interfaces will be emitting built components, you can declare the return type as the type being built.