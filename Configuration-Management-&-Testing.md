### Advanced Component Configuration

The container allows properties to be injected by value - these get converted to the required type at run-time. But sometimes its necessary to have different configuration values for eg Test-time vs Production. 

This simplifies the process of integration testing. One way to achieve this is to use a SpringPropertyPlaceholderConfigurer. Declare place-holders, as follows: 

```xml
<component class="Knight" key="knight">        
    <property name="damselsRescued" value="${damsels.rescued}">
</component>
```    