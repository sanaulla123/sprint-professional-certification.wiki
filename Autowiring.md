### Advantages:
- Helps in reducing the use of property and constructor args there by making the configuration less verbose.
- Easy to expand by adding new dependencies without the need to revisit the configuration changes
- Provides the flexibility to explicit wiring when the dependencies are stable

### Modes:
- no (default) - beans are not autowired and they have to be explicitly associated using property or constructor args
- byName - beans are autowired using the property name in the bean and the name of the bean declared in XML configuration
- byType - beans are autowired using the type of the property in the bean and the type of the bean defined in XML. If more than one bean exists of that type an exception is thrown
- constructor - same like byType but looks for beans defined in XML as required in the constructor arg type. 
