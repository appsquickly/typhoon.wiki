##Manual Instantiation (cmd-line apps, librarires, tests, etc). 

Manual instantiation can be used anywhere a Typhoon assembly is required. 

```objc
TyphoonComponentFactory* factory = [[TyphoonBlockComponentFactory alloc] 
    initWithAssemblies:@[
      [MiddleAgesAssembly assembly]
]];

Knight* knight = [(MiddleAgesAssembly*) factory basicKnight];
```