#What is an Infrastructure Component?

Infrastructure components are _special_ in the sense that they, if defined, are recognised automatically by the container. These components have a special meaning and purpose in Typhoon and will be picked up and registered separately from your application components.

These are the infrastructure components recognised by Typhoon: 

###<a href="http://www.typhoonframework.org/docs/latest/api/protocol_typhoon_component_factory_post_processor-p.html">TyphoonComponentFactoryPostProcessor</a>

This component is a post processor of the TyphoonComponentFactory. It can be used to mutate the TyphoonDefinition's registered with the container. 

###TyphoonComponentPostProcessor

This component has the ability to process components after they have been instantiated by the container.

###<a href="http://www.typhoonframework.org/docs/latest/api/protocol_typhoon_type_converter-p.html">TyphoonTypeConverter</a>

The type converter, as described in <a href="https://github.com/typhoon-framework/Typhoon/wiki/Configuration-Management-%26-Testing">Configuration-Management-&-Testing</a>, is also an infrastructure component. When defined it will be picked up and registered automatically.

## Ordering post processors

Using the TyphoonOrdered protocol the order in which the TyphoonComponentFactoryPostProcessor and TyphoonComponentPostProcessor can be controlled. Any post processors registered will be sorted before applied.