If you wish, you can define a factory protocol along with run-time arguments. 

For example, instead of having a controller as follows:

```objective-c
@interface FriendListViewController

@property (nonatomic, strong, readonly) MyAssembly* assembly;

@end
```

We can instead define:

```objective-c
@interface FriendListViewController

@property (nonatomic, strong, readonly) id<UserDetailsControllerFactory> detailsControllerFactory;

@end
```

We then have the MyAssembly interface conform to this protocol, so that we can inject it into the FriendListViewController as follows: 

```objective-c
- (id)friendListController
{
 return [TyphoonDefinition withClass:[FriendListViewController class]
 configuration:^(TyphoonDefinition *definition) {

 [definition injectProperty:@selector(detailsControllerFactory) with:self];
 }];
}
```

