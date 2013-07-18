In case you want to add metadata to a binding you can add one or more metadata elements to a bdingsing like shown in the following example:

<pre class="syntax brush-xml">
```text
<module name="myXmlConfigurationModule">
    <bind service="MyNamespace.IMyService, MyAssembly"
          to="MyNamespace.MyServiceImplementation, MyAssembly">
        <metadata key="class" v alue="red"/>
    </bind>
</module>
```
</pre>

Continue reading: [[Extending the syntax]]