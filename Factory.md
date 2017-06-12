# Factory

> Factory pattern is primarily used when the underlying concrete class must be determined dynamically or when the steps to create the object are similar in complexity.

- The factory design pattern is probably one of the most popular design patterns in the history of object-oriented programming (OOP).
- There are cases where object creation is a rather complex process and the factory design pattern can help.
  - For example, you may need to decide which concrete class instance to create and cast onto a common interface. 
  - In such cases, you simply create a factory method, which takes all the steps to create and return an object instance. 
  
## Case Study: FI Documents for Parties

![](img/factory_case.png)

| Name | Type | Description |
| --- | --- | --- |
| ZDESIGNP_FACTORY_1 | PROG | Requesting class names from user |
| ZDESIGNP_FACTORY_2 | PROG | Requesting understandable labels from the user |
| ZDESIGNP_FACTORY_3 | PROG | Factory method in factory class |
| ZDESIGNP_FACTORY_4 | PROG | Factory method in own class |