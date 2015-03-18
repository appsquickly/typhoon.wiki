* Typhoon version 2.0.0 introduces API stability and backward compatibility. 
* Typhoon version 3.0.0 begins a formal change log. 

# Version 3.0.2

Corrects bug where TyphoonConfig uses wrong bundle when Typhoon is linked as a Swift Framework. 

# Version 3.0.1

* Corrects .gitmodule url for OCLogTemplate dependency


# Version 3.0.0

* Introduces TyphoonAssemblyActivator and adds new TyphoonComppnentFactory ***protocol*** to the TyphoonAssembly interface. This simplifies usage by making the TyphoonComponentFactory ***class***, essentially private. Also provides a consistent way to bootstrap Typhoon between Swift and Objective-C applications. 
* Introduces auto-wiring Macros for Objective-C
* Allows to use TyphoonConfig as runtime argument (and all other injections)
* Swift bug fixies, general bug-fixes and improvements. 

(Pending documentation)

* Typhoon matcher
* Typhoon injected xib view