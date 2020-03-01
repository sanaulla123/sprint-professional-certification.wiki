- Use `autowire` or `default-autowire` (at the `<beans>` level) to select the mode of autowiring. Permissible values include- no, byName, byType, constructor.
- Use `autowire-candidate` to true or false to include or exclude the bean in autowiring (Setting this to false is only specific to byType and doesn't prevent autowiring byName)
- Use `default-autowire-candidate` to set the autowiring selection at the beans level. Can you regular expression to match all the beans. The `autowire-candidate` at the bean level takes precedence.
- The attributes above help in selecting the candidates for autowiring i.e in declaring whether the bean is available to be injected via autowiring or not.

### Advantages
- Helps in reducing the use of property and constructor args there by making the configuration less verbose.
- Easy to expand by adding new dependencies without the need to revisit the configuration changes
- Provides the flexibility to explicit wiring when the dependencies are stable

### Modes
- no (default) - beans are not autowired and they have to be explicitly associated using property or constructor args
- byName - beans are autowired using the property name in the bean and the name of the bean declared in XML configuration
- byType - beans are autowired using the type of the property in the bean and the type of the bean defined in XML. If more than one bean exists of that type an exception is thrown
- constructor - same like byType but looks for beans defined in XML as required in the constructor arg type. 

### Disadvantages/Limitations
- Autowiring to be applied consistently across the project and not to one or two beans
- Cannot autowire primitive types
- explicit dependencies via property and constructor arg override autowiring
- relationship between the beans and their dependencies is not documented explicitly
- It might be a problem when using byType or constructor mode and there is more than one bean in the container for the same type. An exception is thrown in such cases (A solution in this case is to set one bean as `primary`)


