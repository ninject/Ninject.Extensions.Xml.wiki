In case you want to add metadata to a binding you can add one or more metadata elements to a bdingsing like shown in the following example:

```xml
<module name="myXmlConfigurationModule">
    <bind service="MyNamespace.IMyService, MyAssembly"
          to="MyNamespace.MyServiceImplementation, MyAssembly">
        <metadata key="class" value="red"/>
    </bind>
</module>
```

Continue reading: [[Extending the syntax]]