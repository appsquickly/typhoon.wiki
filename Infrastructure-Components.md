#What is an Infrastructure Component?

Infrastructure components are _special_ in the sense that they, if defined, are recognised automatically by the container. These components have a special meaning and purpose in Typhoon and will be picked up and registered separately from your application components.

The current infrastructure components recognised by Typhoon are: 

###<a href="http://www.typhoonframework.org/docs/latest/api/protocol_typhoon_component_factory_post_processor-p.html">TyphoonComponentFactoryPostProcessor</a>

Use this if you want to process all the component definitions in the factory after it has been loaded. It can be useful if you for some reason want to mutate the TyphoonDefinition's registered with the container.

The <a href="http://www.typhoonframework.org/docs/latest/api/interface_typhoon_property_placeholder_configurer.html">TyphoonPropertyPlaceholderConfigurer</a> is an example of a TyphoonComponentPostProcessor.

###TyphoonComponentPostProcessor

Use this if you want to process a component after it has been instantiated by the container.

#### Ordering post processors

The above post processors supports being ordered if needed. In order for your implementation to be ordered implement the TyphoonOrdered protocol. Any post processors registered will be sorted before applied.

###<a href="http://www.typhoonframework.org/docs/latest/api/protocol_typhoon_type_converter-p.html">TyphoonTypeConverter</a>

The type converter is also an infrastructure component. When defined it will be picked up and registered automatically as described <a href="https://github.com/typhoon-framework/Typhoon/wiki/What%20can%20be%20Injected#typhoon-config">here</a>.
