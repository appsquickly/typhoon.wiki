To pass primitive values into assembly interface as run-time argument wrap them into NSValue. 

## How to wrap primitive value into NSValue

All primitive values can be wrapped into NSValue (or its subclass NSNumber). 

### Example: Inject scalar values

For example you have an object:
```objc
@interface People : NSObject
@property (nonatomic, string) NSString *name;
@property (nonatomic) NSUInteger age;
@end
```
and you want to inject `age` property as run-time argument. 
Prepare definition for that:
```objc
- (People *)peopleWithAge:(NSNumber *)age
{
    return [TyphoonDefinition withClass:[People class] configuration:^(TyphoonDefinition *definition) {
        [definition injectProperty:@selector(age) with:age];
    }];
}
```
then call you factory via assembly interface, like this:
```objc
People *people = [factory peopleWithAge:@23]; //Passed NSNumber will be unwraped into NSUInteger
```