# FAQ

***

## Compatibility

Spring-Objective-C can be used with OSX and iOS. It has not been tested with GnuStep. It was built with ARC, but should also work with garbage collection and 32 bit environments. 

***
## Isn't Objective-C a dynamic language? 

Yes, and I love categories, method swizzling, duck-typing, class clusters, accociative references in categories, and all that cool stuff. None of these are replacements for DI. DI is just a design pattern, and the thing about design patterns is that they're often relevant in more than one language. 

Besides, around three years ago, people said that <a href="http://stackoverflow.com/questions/309711/dependency-injection-framework-for-cocoa"> you don't need Dependency Injection in Objective-C</a>. Now there are around 15 different dependency injection containers. So the question becomes which approach do you like best? 

You can even do dependency injection without a container. (It's simple, after all). Having a container helps though. 


***
## Why XML? 

I'm not saying XML is the ultimate destination. ___But I think it's already an improvement if you want:___

* Dependencies declared in any order. (The order that makes sense).  
* Non-invasive.
* Modularization of application assembly details.  
* Ability to configure components for use in eg test vs production scenarios. 
* Both initializer and property injection. 

Also, XML with GUI tools takes less CPU and memory on constrained devices than a usable DSL. This is the approach Apple takes with Story Boards and Interface Builder. 

The key thing is that the container can support the above goals. Stay tuned for more DI styles in the coming weeks. I have a GUI tool planned! 

