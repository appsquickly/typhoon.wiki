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


