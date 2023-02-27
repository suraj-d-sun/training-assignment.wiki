# Java Fundamentals

## Declarations and Access Controls
In Java, a class is a blueprint or template for creating objects that have a specific set of  attributes (instance variables) and behaviors (methods). Classes define the properties and behaviors of objects that will be created based on them. This is a class declaration. The class body (the area between the braces) contains all the code that provides for the life cycle of the objects created from the class, constructors for initializing new objects, declarations for the fields that provide the state of the class and its objects, and methods to implement the behavior of the class and its objects.
```
[access modifier] class ClassName {
    // class variables
    // constructors
    // methods
}
```
Access control in Java refers to the ability to restrict access to classes, methods, and variables in a program. Java provides four access modifiers that can be used to control the visibility of classes, methods, and variables:

1. `Public`: Public classes, methods, and variables can be accessed from any class in any package.
1. `Private`: Private classes, methods, and variables can only be accessed within the same class. They are not visible outside the class.
1. `Protected`: Protected methods and variables can only be accessed within the same class, or by subclasses in the same package or in a different package. Protected classes are not allowed in Java.
1. `Default (no modifier)`: Classes, methods, and variables with no access modifier (also known as package-private) can only be accessed within the same package. They are not visible outside the package.

_In addition to the access modifiers, Java also has access specifiers that can be used to control access to different parts of a program. These include `final`, `static`, `abstract`, and `synchronized`._

## Declare Classes

In object-oriented programming, a class is a blueprint or template for creating objects that share similar properties and behavior. A class is essentially a user-defined data type that encapsulates data and methods (functions) that operate on that data. 

In Java, a class declaration begins with the class keyword, followed by the class name, and then the class body enclosed in curly braces. The class body contains the fields (variables) and methods that define the class's behavior.

```
public class Person {
    // Fields (instance variables)
    private String name;
    private int age;

    // Constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Methods
    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}
```

In this example, we've declared a `Person` class that has two fields (`name` and `age`) and four methods (`setName()`, `setAge()`, `getName()`, and `getAge()`). The `setName()` and `setAge()` methods are used to set the name and age fields, respectively. The `getName()` and `getAge()` methods are used to retrieve the name and age fields, respectively.

## Declare Interfaces
In Java, an interface is a collection of method signatures (with no implementation) that define a set of behaviors that a class can implement. Any class that implements an interface must implement all of its methods. Interfaces are declared using the `interface` keyword, and can contain only method signatures, default methods, and static methods (but not instance variables). 

Here is an example of an interface declaration:

```
public interface MyInterface {
   public void method1();
   public void method2();
}
```

To implement an interface, a class uses the `implements` keyword and provides an implementation for each method in the interface :

```
public class MyClass implements MyInterface {
   public void method1() {
      // implementation for method1
   }

   public void method2() {
      // implementation for method2
   }
}
```
### Why do need the Interfaces?

1. **To achieve abstraction** : Interfaces allow you to separate the specification of a class from its implementation. By defining an interface, you can hide the details of a class and only expose its essential features.

1. **To define a contract between components** : Interfaces can be used to define a contract between different components of a system. By specifying an interface, you can define the expected behavior of a component and ensure that any class that implements that interface conforms to that behavior.

1. **To provide a common language for communication** : Interfaces can be used as a common language between different parts of a system. By agreeing on an interface, different parts of a system can communicate with each other and share information in a standardized way.

1. **To enable multiple inheritance** : Java does not allow multiple inheritance of classes, but it does allow a class to implement multiple interfaces. This can be useful when you want to combine the behavior of multiple classes in a single class

## Declare Class Members
## Constructors, Destructors
## Access Modifiers (Public, Private, Protected)
## Initialization Blocks
## Arrays, Enums
## Naming Conventions