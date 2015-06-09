##Manual Instantiation (cmd-line apps, librarires, tests, etc). 

Manual instantiation can be used anywhere a Typhoon assembly is required. 

```objc
MiddleAgesAssembly *mainAssembly = [[MiddleAgesAssembly new] 
    activateWithCollaboratingAssemblies:@[
      [QuestsAssembly new]
    ]];
Knight* knight = [mainAssembly basicKnight]; 
```