By using [[plist integration]], Typhoon will ensure that the storyboard (if any) defined with `UILaunchStoryboardName`  in your application's plist is an instance of `TyphoonStoryboard`. Use exactly as you would a normal Storyboard, with the added benefit that dependencies will  be injected according to the definitions in your TyphoonAssembly class(es). 

The TyphoonComponentFactory will be retained by the storyboard, and so persists throughout the life-cycle of your application. 

By default Typhoon will inject by matching the type of the UIViewController to a component in the assembly. Optionally, you can specify which definition should be used for each viewController using the 'typhoonKey' runtime attribute.  Example:

![TyphoonStoryBoard](http://www.typhoonframework.org/typhoon-storyboard.png) 


###Creating a new Storyboard Programmatically

If you wish to create additional storyboards programmatically, as some people do, for example, do provide one storyboard per use-case: 

**On the fly:**

```Objective-C
UIStoryboard *board = [TyphoonStoryboard storyboardWithName:@"AStoryBoardName" 
    factory:factory bundle:[NSBundle mainBundle]];
```

**In an assembly:**

```Objective-C
- (UIStoryboard *)storyboard
{
    return [TyphoonDefinition withClass:[TyphoonStoryboard class] configuration:^(TyphoonDefinition *definition) {
        [definition useInitializer:@selector(storyboardWithName:factory:bundle:)
            parameters:^(TyphoonMethod *initializer) {
                [initializer injectParameterWith:@"StoryboardName"];
                [initializer injectParameterWith:self];
                [initializer injectParameterWith:[NSBundle mainBundle]];
            }];
    }];
}
```

where 'factory' is obtained using the the approach described in <a href="https://github.com/typhoon-framework/Typhoon/wiki/Obtaining-Built-Components#proceeding-from-one-object-graph-to-another">proceeding from one object graph to another</a>

<br/>
<br/>

**See also:** Storyboards work well in conjunction with [Autowiring](Autowiring (Objective-C))
