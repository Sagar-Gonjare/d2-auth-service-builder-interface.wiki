# CONSTRUCTOR OVERLOADING :
***
> In Java, we can overload constructors like methods. The constructor overloading can be defined as the concept of having more than one constructor with different parameters so that every constructor can perform a different task.

> ## Types of Constructors in Java : 
> > 1. Default Constructor.
> > 2. Parameterized Constructor.
> > 3. Copy Constructor.

> ## What are Constructors in Java?
> > * In Java, a Constructor is a block of codes similar to the method. It is called when an instance of the class is created. 
> > * At the time of calling the constructor, memory for the object is allocated in the memory. 
> > * It is a special type of method that is used to initialize the object. 
> > * Every time an object is created using the new() keyword, at least one constructor is called.
> > * Constructor overloading is based on the concept of polymorphism, where different constructors with the same name but different parameter lists can be called based on the arguments passed during object creation.

> ## Need of Constructors in Java?
> > * If we talk about a class then it will have some class variables (like length, breadth, and height). 
> > * But when it comes to creating its object then there with no value defined for its dimensions. 
> > * So constructors are used to assign values to the class variables at the time of object creation, either explicitly done by the programmer or by Java itself

> ## Rules for writing constructors are as follows?
> > * The constructor(s) of a class must have the same name as the class name in which it resides.
> > * A constructor in Java can not be abstract, final, static.
> > * Access modifiers can be used in constructor declaration to control its access.