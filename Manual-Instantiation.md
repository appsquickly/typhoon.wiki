##Manual Instantiation (cmd-line apps, librarires, tests, etc). 

Manual instantiation can be used anywhere a Typhoon assembly is required. 

```objc
MiddleAgesAssembly *mainAssembly = [MiddleAgesAssembly assembly];
QuestsAssembly *quests = [QuestsAssembly assembly];
[[TyphoonAssemblyActivator withAssemblies:@[mainAssembly, quests]] activate];
Knight* knight = [mainAssembly basicKnight]; 
```