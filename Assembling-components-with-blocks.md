**Block Assembly** | [Xml Assembly](Assembling-Components-in-XML) | [[Autowiring]] | [[Using-assembled-components]] | [[Incorporating]] | [[Configuration-Management-&-Testing]] 

#Setting up a Dependency Injection Container

![Typhoon-appcode](http://www.appsquick.ly/Typhoon-appcode.png)

First, create a sub-class of TyphoonAssembly as follows:


 ```objective-c
@interface MiddleAgesAssembly : TyphoonAssembly

- (id)basicKnight;

- (id)cavalryMan;

- (id)defaultQuest;

@end
```

Add the method names in the header. This will allow compile-time checking and IDE code-completion, when injecting by reference or resolving components from the container.

. . . Now simply define the components: 

