[Block Assembly](Assembling-Components-with-Blocks) | [Xml Assembly](Assembling-Components-in-XML) | **Autowiring** | [[Using-assembled-components]] | [[Incorporating]] | [[Configuration-Management-&-Testing]] 

<br/>


In simple cases you may wish to use (Guice-style) auto-wiring by type:


### Shorthand Namespace

In your main prefix header file (or somewhere appropriate) add the following: 

```objective-c
#define typhoon_shorthand 
```
This will allow 'autoWire' as a shorthand to 'typhoon_autoWire'. 

## Add the autoWire macro to your class

```objective-c
@implementation AutoWiringKnight
autoWire(@selector(quest), @selector(horse)) //Comma separated list of property names. 

//Main implementation body here

@end
```

<br/>

#Now use your component

```objective-c
TyphoonComponentFactory* factory = [[TyphoonComponentFactory alloc] init];
Knight* knight = [factory componentForType:[Knight class]];
```

You can mix-and-match auto-wiring with other assembly styles: 

```objective-c
TyphoonComponentFactory* factory = [TyphoonComponentFactory defaultFactory];
Knight* knight = [factory componentForType:[Knight class]];
```



<br/>

##Autowiring Features

* Auto-wiring will match by a single instance of the required class or protocol. 
* Adding the auto-wiring macro to a class will register that class with the container, if it is not already. 
* Auto-wiring is only available for property style injection (initializer not supported). 
* You can mix-and-match auto-wiring with other assembly types. 


