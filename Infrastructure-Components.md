#What is an Infrastructure Component?

Infrastructure components are _special_ in the sense that they, if defined, are recognised automatically by the container. These components have a special meaning and purpose in Typhoon and will be picked up and registered separately from your application components.

The current infrastructure components recognised by Typhoon are: 

###<a href="http://typhoonframework.org/docs/latest/api/protocol_typhoon_definition_post_processor-p.html">TyphoonDefinitionPostProcessor</a>

Use this if you want to process reconfigure or mutate definitions after they've been loaded, but before instantiation.  As shown in the documentation link above, Typhoon uses several of these post-processors internally. If required you may register one ore more of your own. 

The <a href="http://www.typhoonframework.org/docs/latest/api/interface_typhoon_config_post_processor.html">TyphoonConfigPostProcessor</a> is an example of an implementation.

###TyphoonInstancePostProcessor

Use this if you want to process a instance after it has been instantiated by the container, for example you could wrap in instance in a proxy that evaluates permissions before making network requests. 

#### Ordering post processors

The above post processors supports being ordered if needed. In order for your implementation to be ordered implement the TyphoonOrdered protocol. Any post processors registered will be sorted before applied.

###<a href="http://www.typhoonframework.org/docs/latest/api/protocol_typhoon_type_converter-p.html">TyphoonTypeConverter</a>

The type converter is also an infrastructure component. When defined it will be picked up and registered automatically as described <a href="https://github.com/typhoon-framework/Typhoon/wiki/What%20can%20be%20Injected#typhoon-config">here</a>.
