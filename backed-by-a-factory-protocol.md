If you wish, you can define a protocol to back your assemblies, for all assembly methods, with or without runtime arguments. 

For example, instead of having a controller as follows:

```objective-c
@interface FriendListViewController

@property (nonatomic, strong, readonly) MyAssembly* assembly;

@end
```

We can instead define:

```objective-c
@protcol UserDetailsControllerFactory

- (id)userDetailsControllerForUser:(User *)user;

@end

@interface FriendListViewController

@property (nonatomic, strong, readonly) id<UserDetailsControllerProvider> provider;

@end
```

We then have the MyAssembly interface conform to this protocol, so that we can inject it into the FriendListViewController as follows: 

```objective-c

@interface MyAssembly : TyphoonAssembly<UserDetailsControllerProvider>
@end

@implementation MyAssembly

- (id)friendListController
{
 return [TyphoonDefinition withClass:[FriendListViewController class]
 configuration:^(TyphoonDefinition *definition) {

 [definition injectProperty:@selector(provider) with:self];
 }];
}

- (id)userDetailsControllerForUser:(User *)user
{
    return [TyphoonDefinition withClass:[UserDetailsViewController class]   
        configuration:^(TyphoonDefinition *definition) {

        [definition useInitializer:@selector(initWithPhotoService:user) 
            parameters:^(TyphoonMethod *initializer) {

            [initializer injectParameterWith:[self photoService];
            [initializer injectParameterWith:user];
        }];
    }];
}

@end
```

**Tip:** Backing your factory methods with a protocol means that, if you inject the assembly your classes do not have a direct dependency on Typhoon. This is considered to be good practice, and in the spirit of dependency injection. 

