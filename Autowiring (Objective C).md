##(Typhoon 3.0 Preview)

Typhoon is capable of performing [all kinds of injections](types of injections). Name it, Typhoon can probably inject the hell out of it. This power and flexibility is invariably needed at certain points in the majority of apps. Often, however, all this is required is simple property injection. In these cases, auto-wiring can save time.  

###Import the TyphoonAutoInjection header

```Objective-C
//This is also included in the umbrella Typhoon.h
#import "TyphoonAutoInjection.h" 
```

###Auto-injecting Classes


**NB:** If you wish to avoid coupling your class to any Typhoon APIs, then define injections in a `TyphoonAssembly` instead. 