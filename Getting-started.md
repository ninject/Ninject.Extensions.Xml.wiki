# Loading MXL modules
In order to use XML configuration you need to create one or more XML files that contain an XML configuration module and publish them with your solution. Once you have created these XML modules you need to tell the kernel to load them using the Load method:

<pre class="syntax brush-csharp">
```text
this.Kernel.Load("myXmlConfigurationModule.xml");
```
</pre>



Continue reading: [[Named Bindings]]