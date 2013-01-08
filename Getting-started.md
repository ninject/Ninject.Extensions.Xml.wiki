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

## module Element
The xml configuration must contain the root element module. This is used to define the unique name of the module using its name attribute. The module element contains one or more bind elements to configure the bindings.

## bind Element
Each bind element defines one Ninject binding. It is comparable to a call to <code class="syntax brush-csharp">kernel.Bind&lt;IService&gt;().To&lt;Service&gt;()</code>.

### service attribute
The service attribute defines the servce type of the binding. It is equivalent to the <code class="syntax brush-csharp">kernel.Bind<IService>()</code> method.

### to attribute
The to attribute defines the implementation type of the binding. It is equivalent to the <code class="syntax brush-csharp">.To&lt;Service&gt;()</code> method.

### toProvider attribute
Alternatively to the "to" attibute you can use the "toProvider" attribute to define a Ninject provider instead of an implementation type. It is equivalent to the <code class="syntax brush-csharp">.ToProvider&lt;ServiceProvider&gt;()</code> method.

### name attribute (optional)
In case you want to configure a named binding you can add an optional "name" attribute to the binding to define the name of the binding.

### scope attribute (optional)
A binding can contain an optional scope attribute that defines the scope. It defaults to transient if none is declared. The following values are allowed:
* **transient**: is equivalent to <code class="syntax brush-csharp">InTransientScope()</code>
* **singleton**: is equivalent to <code class="syntax brush-csharp">InSingletonScope()</code>
* **thread**: is equivalent to <code class="syntax brush-csharp">InThreadScope()</code>
* **request**: is equivalent to <code class="syntax brush-csharp">InRequestScope()</code> this option requires that you are using the Ninject.Web.Common.Xml extension

## Type definitions
All the types configured by the bindings must be defined as assembly qualified names: http://msdn.microsoft.com/de-de/library/system.type.assemblyqualifiedname.aspx

Continue reading: [[Named Bindings]]