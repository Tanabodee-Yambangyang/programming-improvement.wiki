## Study.
Summary of [Inheritance and Composition: A Python OOP Guide](https://realpython.com/inheritance-composition-python/) - An Overview of Inheritance in Python from [Real Python](https://realpython.com/) 

* **Inheritance** models what is called an is a relationship. This means that when you have a Derived class that inherits from a Base class, you created a relationship where Derived is a specialized version of Base.

* In an inheritance relationship
  - Classes that inherit from another are called derived classes, subclasses, or subtypes.
  - Classes from which other classes are derived are called base classes or super classes.
  - A derived class is said to derive, inherit, or extend a base class.

* [Liskov substitution principle](https://en.wikipedia.org/wiki/Liskov_substitution_principle) "in a computer program, if S is a subtype of T, then objects of type T may be replaced with objects of type S without altering any of the desired properties of the program"
* Everything in Python is an object. Modules are objects, class definitions and functions are objects, and of course, objects created from classes are objects too. This is because every class you create in Python implicitly derives from `object`.

* Every class that you create in Python will implicitly derive from object. The exception to this rule are classes used to indicate errors by raising an [exception](https://realpython.com/courses/python-exceptions-101/). `BaseException` is a base class provided for all error types. To create a new error type, you must derive your class from `BaseException` or one of its derived classes. The convention in Python is to derive your custom error types from Exception, which in turn derives from `BaseException`.

* Inheritance is the mechanism you’ll use to create **hierarchies** of related classes. These related classes will share a common interface that will be defined in the base classes. Derived classes can specialize the interface by providing a particular implementation where applies.
* **Abstract base classes** exist to be inherited, but never instantiated. Python provides the abc module to define abstract base classes. The [abc module](https://docs.python.org/3/library/abc.html#module-abc) in the Python standard library provides functionality to prevent creating objects from abstract base classes.

* When you derive one class from another, the derived class inherits both
  1. **The base class interface:** The derived class inherits all the methods, properties, and attributes of the base class.
  2. **The base class implementation:** The derived class inherits the code that implements the class interface.

* Rules of using inheritance
  - **Use inheritance to reuse an implementation:** Your derived classes should leverage most of their base class implementation. <br>They must also 
     model an **is a** relationship.
  - **Implement an interface to be reused:** When you want your class to be reused by a specific part of your application, you implement the required 
    interface in your class, but you don’t need to provide a base class, or inherit from another class.

* If you are not careful, inheritance can lead you to a huge hierarchical structure of classes that is hard to understand and maintain. <br>This is known as the **class explosion problem**.

* **Multiple inheritance** is the ability to derive a class from multiple base classes at the same time.


## Programming.
Summary of Python Object-Oriented Programming (OOP) Exercise: Classes and Objects Exercises.

In Python Object-Oriented Programming (OOP) Exercise: Classes and Objects Exercises. Vehicle is a super class of both Bus and Car classes. Both bus and car classes inherited all attributes and methods from Vehicle class. But both Bus and Car has their own uniqueness for example the default values of capacity attribute is different in each classes, in Bus class the default value of capacity is 50 while in Car class the default value of capacity is 4. Also the fare method in Bus class is deference from others. 