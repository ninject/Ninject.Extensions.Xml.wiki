This extension allows users to create Ninject modules using XML and load them at runtime. Because XML is not a programming language, these modules are naturally not as powerful as those defined using code.

This is the main reason why you should stick with code based configuration whenever possible. The only situation where you should use xml based configuration is when you need to replace bindings post compilation to configure your application. In this situation you still shouldn't use xml configuration for all bindings but rather mix the two ways and do code configuration for all bindings that don't need to be replaced and just have a few xml binding configurations.

Continue reading: [[Basic XML Configuration Syntax]]