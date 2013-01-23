# FAQ

***

## Compatibility

Spring-Objective-C can be used with OSX and iOS. It has not been tested with GnuStep. It was built with ARC, but should also work with garbage collection and 32 bit environments. 

***
## Isn't Objective-C a dynamic language? 

Yes, and I love categories, method swizzling, duck-typing, class clusters, associative references in categories, and all that cool stuff. None of these are replacements for DI. They were certainly required in order to implement the kind of DI container I wanted (look at the code). 

And to quote Barry Wark, of <a href="http://physionconsulting.com/web/Home.html">Physion Consulting</a> -- _"After re-reading Brad Cox's paper, I agree... he is a hero. But a system that allows late binding is not the same as DI"._ 

I don't know of an expert arguing that Dependency Injection is not required, although in the case of the
Ruby programming language the current consensus is that you don't need a library to do it. 

***

## Doesn't Dependency Injection Just Shift Coupling Elsewhere? 

If by elsewhere you mean from _everywhere_ to _one place_, and (in the case of statically compiled languages) from compile-time to runtime . . .  then yes! That is <a href="http://en.wikipedia.org/wiki/Dependency_injection">the purpose of dependency injection</a>.

## Is this ___all___ of Spring in Objective-C?

No, its just a light-weight, Spring-style DI container. I personally think that Spring is an excellent DI container, and it's huge popularity and availability in several languages says so. With regards to other Spring Portfolio products: some I like, and some I don't. 

## Doesn't XML Suck? 

No, not really. It gets the job done. Please read <a href="https://github.com/jasperblues/Typhoon/wiki/Does-this-mean-XML%3F">this</a>. If you don't like it you can use the <a href="https://github.com/jasperblues/Typhoon/wiki/Assembling-components-with-blocks">block-based assembly</a> or macros (coming soon). 

## How much resources does the container use on my device at start-up. 

Profiling results coming soon. In the meantime - not much. Certainly less than parsing a web page with a UIWebView. About the same as parsing a JSON response from a network request. . . Afterwards, the the resulting efficiencies with memory management and prototype-scoped view controllers will pay off. 

[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/0e47e2f2028b2badfc88e13f95914938 "githalytics.com")](http://githalytics.com/jasperblues/Typhoon)
