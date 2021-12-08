A popular principle is the dependency inversion principle, which advocates the usage of interfaces as a mechanism of decoupling. Knowing when to create an interface versus using a class directly, is not always an obvious decision. Sometime a POCO (Plain Old C# Object) will suffice. 

Before creating an interface you should ask your self: 

* Does the class do more than exchange, validate, and format data? 
* Does the implementation require additional libraries and or introduce dependencies separate from the interface?
* Is the implementation non-trivial?
* Will you ever create more than one implementation of the interface, or is there value in doing so?

In summary, it isn't always necessary to create an interface, sometimes you are just repeating yourself.

See: 
https://stackoverflow.com/questions/52519986/using-interfaces-for-viewmodels

