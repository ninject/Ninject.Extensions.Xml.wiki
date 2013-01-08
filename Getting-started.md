# Loading MXL modules
In order to use XML configuration you need to create one or more XML files that contain an XML configuration module and publish them with your solution. Once you have created these XML modules you need to tell the kernel to load them using the Load method:

<pre class="syntax brush-csharp">
```text
this.Kernel.Load("myXmlConfigurationModule.xml");
```
</pre>

# Basig XML Configuration Syntax
The xml file must contain an xml configuration module like shown this the following example:

<pre class="syntax brush-xml">
```text
<module name="myXmlConfigurationModule">
    <bind service="MyNamespace.IMyService, MyAssembly"
          to="MyNamespace.MyServiceImplementation, MyAssembly" />
    <bind service="MyNamespace.IMyOtherService, MyAssembly"
          to="MyNamespace.MyOtherServiceImplementation, MyAssembly" />
</module>
```
</pre>


Continue reading: [[Named Bindings]]