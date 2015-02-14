##Manual Instantiation (cmd-line apps, librarires, tests, etc). 

Manual instantiation can be used anywhere a Typhoon assembly is required. 

```objc
MiddleAgesAssembly *assembly = [MiddleAgesAssembly assembly];
[[TyphoonAssemblyActivator withAssemblies:@[assembly]] activate];
Knight* knight = [assembly basicKnight]; 
```