[[Assembling Components]] | [[Using-assembled-components]] | **Incorporating**

There's a Spring Objective-C installer and IDE plugin for Xcode coming soon. Meanwhile, to integrate Spring Objective-C into your project do the following: 

*Manual* 

* Copy the files from the 'Source' directory into your project. 
* Click on the target. 
* In "other linker flags" add "-lxml2" 
* In "header search paths" add "${SDKROOT}/usr/include/libxml2" 

*CocoaPods*

Spring Objective-C is also available through <a href="http://cocoapods.org/">CocoaPods</a>
