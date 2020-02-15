## application-context

It represents the Spring IoC container and is responsible for instantiating, configuring and assembling the beans. It gets it's instructions from the configuration metadata written in XML or in Java code. 

Different implementations of application-context are:
- ClassPathXmlApplicationContext - in this the configuration is read from an XML file present in the classpath
- FileSystemXmlApplicationContext - in this the configuration is read from an XML file present in the file system (generally outside of the classpath)
