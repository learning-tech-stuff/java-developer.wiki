# Java Fundamentals
This part is done with ChatGPT help. If you need any more information you can find them everywhere. For me it is best to have interview questions examples here.

## Basic Syntax
**1. What is Java?**
   - **Answer:** Java is a high-level, object-oriented, and platform-independent programming language developed by Sun Microsystems. It follows the principle of "Write Once, Run Anywhere" (WORA), meaning that Java code can run on any device that has the Java Virtual Machine (JVM).

**2. Explain the main features of Java.**
   - **Answer:** Java features include:
     - Object-oriented
     - Platform-independent
     - Simple and easy to learn
     - Secure
     - Robust and reliable
     - Multithreaded
     - Architecture-neutral

**3. What is the difference between JDK, JRE, and JVM?**
   - **Answer:**
     - **JDK (Java Development Kit):** It is a software development kit that includes the necessary tools, executables, and binaries for compiling, debugging, and running Java applications.
     - **JRE (Java Runtime Environment):** It provides the runtime environment for executing Java applications. It includes the JVM, libraries, and other components needed for running Java programs.
     - **JVM (Java Virtual Machine):** It is a virtual machine that executes Java bytecode. JVM is responsible for translating Java bytecode into machine-specific code.

**4. What is the purpose of the `main` method in Java?**
   - **Answer:** The `main` method is the entry point of a Java program. It is the method that JVM calls to start the execution of a Java application. The signature of the main method is `public static void main(String[] args)`.

**5. Differentiate between primitive data types and reference data types in Java.**
   - **Answer:**
     - **Primitive Data Types:** They are basic data types provided by Java and are not objects. Examples include `int`, `char`, `float`, `boolean`.
     - **Reference Data Types:** They are object-oriented and refer to objects. Examples include `String`, arrays, and user-defined classes.

**6. How do you declare a variable in Java?**
   - **Answer:** You can declare a variable in Java using the following syntax:
     ```java
     dataType variableName;
     ```

**7. Explain the significance of the `final` keyword in Java.**
   - **Answer:** The `final` keyword is used to make a variable, method, or class constant and unmodifiable. Once a variable is declared as `final`, its value cannot be changed. For methods, it prevents method overriding, and for classes, it prevents inheritance.

**8. What are the different access modifiers in Java?**
   - **Answer:** Java has four access modifiers:
     - `public`: Accessible from anywhere.
     - `protected`: Accessible within the same package and subclasses.
     - `default` (no modifier): Accessible within the same package.
     - `private`: Accessible only within the same class.

**9. What is the purpose of the `static` keyword in Java?**
   - **Answer:** The `static` keyword in Java is used to create class members that belong to the class rather than instances of the class. It is commonly used for static variables and methods. Static members are shared among all instances of the class.

**10. How is memory managed in Java?**
   - **Answer:** Memory in Java is managed through automatic garbage collection. The Java Virtual Machine (JVM) automatically reclaims memory by identifying and removing objects that are no longer in use.

**11. What is the difference between `==` and `.equals()` in Java?**
   - **Answer:**
     - `==` compares object references.
     - `.equals()` is a method that is used to compare the contents of two objects. It needs to be explicitly overridden in the class for meaningful comparison.

**12. How do you convert a string to an integer in Java?**
   - **Answer:**
     - Using `Integer.parseInt(String str)` method:
       ```java
       String str = "123";
       int num = Integer.parseInt(str);
       ```

**13. Explain the significance of the `this` keyword in Java.**
   - **Answer:** The `this` keyword refers to the current instance of the class. It is used to distinguish instance variables from local variables when they have the same name. It can also be used to call one constructor from another in the same class.

**14. What is method overloading?**
   - **Answer:** Method overloading is a feature that allows a class to have more than one method with the same name but different parameters. The methods must differ in the type or number of their parameters.

**15. Explain the difference between `break` and `continue` statements.**
   - **Answer:**
     - `break`: It is used to terminate a loop or switch statement and transfers control to the statement following the terminated loop or switch.
     - `continue`: It is used to skip the rest of the code inside a loop for the current iteration and proceed to the next iteration.

**16. What is the purpose of the `super` keyword in Java?**
   - **Answer:** The `super` keyword in Java is used to refer to the immediate parent class object. It is used to invoke the parent class methods, access parent class fields, and call the parent class constructor.

**17. How do you create and initialize an array in Java?**
   - **Answer:**
     - Declaration: `dataType[] arrayName;`
     - Initialization: `dataType[] arrayName = {value1, value2, ...};`

**18. What is the difference between `ArrayList` and `LinkedList`?**
   - **Answer:**
     - `ArrayList`: It uses a dynamic array to store elements. It provides fast random access but slower insertion and deletion of elements.
     - `LinkedList`: It uses a doubly-linked list to store elements. It provides fast insertion and deletion but slower random access.

**19. How do you handle exceptions in Java?**
   - **Answer:**
     - Using `try`, `catch`, `finally` blocks:
       ```java
       try {
           // code that may throw an exception
       } catch (ExceptionType e) {
           // code to handle the exception
       } finally {
           // code that always executes, whether there is an exception or not
       }
       ```
**20. Explain the concept of multi-threading in Java.**
   - **Answer:** Multi-threading is a concurrent execution of two or more threads. A thread is a lightweight process that shares the same resources but runs independently. Java supports multi-threading through the `Thread` class or the `Runnable` interface.

**21. What is the difference between `wait()`, `notify()`, and `notifyAll()` in Java?**
   - **Answer:**
     - `wait()`: It causes the current thread to wait until another thread invokes the `notify()` or `notifyAll()` method.
     - `notify()`: It wakes up one of the threads that are currently waiting in the `wait()` method.
     - `notifyAll()`: It wakes up all the threads that are currently waiting in the `wait()` method.

**22. How does the `try-with-resources` statement work in Java?**
   - **Answer:**
     - The `try-with-resources` statement is used to automatically close resources (like files, sockets, etc.) when they are no longer needed. It simplifies resource management and ensures that resources are closed properly.

   ```java
   try (ResourceType resource = new ResourceType()) {
       // Code that uses the resource
   } catch (ExceptionType e) {
       // Exception handling
   }
   ```

*23. Explain the concept of garbage collection in Java.**
   - **Answer:** Garbage collection in Java is the process of automatically reclaiming memory occupied by objects that are no longer in use. The Java Virtual Machine (JVM) has a built-in garbage collector that runs in the background and identifies unreferenced objects, freeing up memory.

**24. What is the purpose of the `transient` keyword in Java?**
   - **Answer:** The `transient` keyword is used in Java to indicate that a variable should not be serialized when the object containing it is serialized. It is often used for sensitive information or temporary data that doesn't need to be persisted.

**25. How do you achieve multiple inheritance in Java?**
   - **Answer:**
     - Java does not support multiple inheritance through class inheritance. However, it can be achieved using interfaces. A class can implement multiple interfaces, effectively achieving multiple inheritance of behavior.

   ```java
   interface Interface1 {
       // Methods and constants
   }

   interface Interface2 {
       // Methods and constants
   }

   class MyClass implements Interface1, Interface2 {
       // Class implementation
   }
   ```

**26. Differentiate between `String`, `StringBuilder`, and `StringBuffer`.**
   - **Answer:**
     - `String`: Immutable; once created, cannot be changed. Concatenation results in a new string.
     - `StringBuilder`: Mutable; allows modification of the content without creating a new object. Not thread-safe.
     - `StringBuffer`: Similar to `StringBuilder` but thread-safe, as its methods are synchronized.

**27. What is the purpose of the `enum` keyword in Java?**
   - **Answer:** The `enum` keyword is used to define a fixed set of constants. Enums are a special type of class that represents a group of named values. They are often used for representing things like days of the week, months, etc.

**28. Explain the principles of OOP (Object-Oriented Programming).**
   - **Answer:**
     - **Encapsulation:** The bundling of data and methods that operate on the data into a single unit (class).
     - **Inheritance:** The ability of a class to inherit properties and behaviors from another class.
     - **Polymorphism:** The ability of a class to take on multiple forms. It includes method overloading and method overriding.

**29. How does the `instanceof` operator work in Java?**
   - **Answer:** The `instanceof` operator in Java is used to test if an object is an instance of a particular class, interface, or subclass. It returns `true` if the object is an instance of the specified type; otherwise, it returns `false`.

   ```java
   if (myObject instanceof MyClass) {
       // Code to be executed if myObject is an instance of MyClass
   }
   ```

**30. What is autoboxing and unboxing in Java?**
   - **Answer:**
     - **Autoboxing:** It is the process of converting a primitive data type into its corresponding wrapper class object. For example, converting `int` to `Integer`.
     - **Unboxing:** It is the process of extracting the primitive data type from its wrapper class object. For example, converting `Integer` to `int`.

**31. Explain the principles of exception handling in Java.**
   - **Answer:** Exception handling in Java is done through the use of `try`, `catch`, `finally`, and `throw` keywords. It allows the programmer to handle errors and unexpected situations gracefully.

   ```java
   try {
       // Code that may throw an exception
   } catch (ExceptionType e) {
       // Code to handle the exception
   } finally {
       // Code that will be executed regardless of whether an exception occurs or not
   }
   ```
**32. What is the significance of the `super` keyword in constructors?**
   - **Answer:** The `super` keyword in constructors is used to invoke the constructor of the immediate parent class. It is often used when the subclass wants to initialize the attributes inherited from the superclass.

   ```java
   class ChildClass extends ParentClass {
       ChildClass() {
           super(); // Invokes the constructor of the ParentClass
           // Additional code for ChildClass constructor
       }
   }
   ```

**33. What are the advantages of using the `final` keyword in Java?**
   - **Answer:**
     - It makes a variable constant and unmodifiable.
     - It prevents method overriding in subclasses.
     - It prevents class inheritance.

**34. Explain the concept of the Java Virtual Machine (JVM) architecture.**
   - **Answer:** The JVM is an abstract machine that provides a runtime environment for executing Java bytecode. It consists of the classloader, runtime data areas, execution engine, and native interface.

**35. How do you handle concurrent modification in Java collections?**
   - **Answer:** Concurrent modification in Java collections can be handled using `Iterator`. Using an `Iterator`, modifications to the collection are performed on the iterator itself, avoiding concurrent modification exceptions.

   ```java
   List<String> myList = new ArrayList<>();
   Iterator<String> iterator = myList.iterator();
   ```
**34. Explain the concept of the Java Virtual Machine (JVM) architecture.**
   - **Answer:** The JVM is an abstract machine that provides a runtime environment for executing Java bytecode. It consists of the classloader, runtime data areas, execution engine, and native interface.

**35. How do you handle concurrent modification in Java collections?**
   - **Answer:** Concurrent modification in Java collections can be handled using `Iterator`. Using an `Iterator`, modifications to the collection are performed on the iterator itself, avoiding concurrent modification exceptions.

   ```java
   List<String> myList = new ArrayList<>();
   Iterator<String> iterator = myList.iterator();
```

**36. Explain the `static` keyword in Java.**
   - **Answer:** The `static` keyword in Java is used to create class-level members that belong to the class rather than instances of the class. It is commonly used for static variables and methods. Static members are shared among all instances of the class.

**37. What is the purpose of the `finally` block in exception handling?**
   - **Answer:** The `finally` block in exception handling is used to specify a block of code that will be executed, regardless of whether an exception is thrown or not. It is often used for cleanup operations, such as closing resources.

   ```java
   try {
       // Code that may throw an exception
   } catch (ExceptionType e) {
       // Code to handle the exception
   } finally {
       // Code that will be executed regardless of whether an exception occurs or not
   }
```

**38. Explain the concept of anonymous classes in Java.**
   - **Answer:** Anonymous classes in Java are classes without a name. They are often used for one-time use and are declared and instantiated simultaneously. They are useful when a small, temporary class is needed.

   ```java
   InterfaceName obj = new InterfaceName() {
       // Implementation of methods
   };
```

**39. What is the purpose of the `volatile` keyword in Java?**
   - **Answer:** The `volatile` keyword in Java is used to indicate that a variable's value may be changed by multiple threads simultaneously. It ensures that any thread reading the variable sees the most recent modification made by any other thread.

**40. How does the `equals()` method differ from the `==` operator in Java?**
   - **Answer:**
     - `==` compares object references.
     - `equals()` is a method that is used to compare the contents of two objects. It needs to be explicitly overridden in the class for meaningful comparison.

**41. What is the purpose of the `break` and `continue` statements in Java?**
   - **Answer:**
     - `break`: It is used to terminate a loop or switch statement and transfers control to the statement following the terminated loop or switch.
     - `continue`: It is used to skip the rest of the code inside a loop for the current iteration and proceed to the next iteration.

**42. Explain the concept of method overloading in Java.**
   - **Answer:** Method overloading is a feature that allows a class to have more than one method having the same name, if their parameter lists are different. It is a form of compile-time polymorphism.

   ```java
   class Example {
       void methodName(int param1) {
           // Method implementation
       }

       void methodName(int param1, int param2) {
           // Method implementation
       }
   }
```

**43. What is the purpose of the `throw` keyword in Java?**
   - **Answer:** The `throw` keyword in Java is used to explicitly throw an exception. It is followed by an instance of the `Throwable` class (or its subclasses), indicating the exception to be thrown.

   ```java
   throw new CustomException("This is a custom exception");
```

44. Explain the concept of method overriding in Java.
   - **Answer:** Method overriding in Java occurs when a subclass provides a specific implementation for a method that is already defined in its superclass. It allows a subclass to provide a specialized version of a method defined in its superclass.

   ```java
   class ParentClass {
       void methodName() {
           // Original implementation
       }
   }

   class ChildClass extends ParentClass {
       @Override
       void methodName() {
           // New implementation in the subclass
       }
```

45. What is the significance of the `synchronized` keyword in Java?
   - **Answer:** The `synchronized` keyword in Java is used to control access to a block of code or a method by multiple threads. It ensures that only one thread can execute the synchronized code at a time, preventing data inconsistencies.

   ```java
   synchronized void synchronizedMethod() {
       // Synchronized method implementation
   }
```

46. Explain the purpose of the `try-with-resources` statement.
   - **Answer:** The `try-with-resources` statement is used for automatic resource management. It ensures that each resource declared in the parentheses is closed at the end of the statement, whether an exception is thrown or not.

   ```java
   try (ResourceType resource = new ResourceType()) {
       // Code that uses the resource
   } catch (ExceptionType e) {
       // Exception handling
   }
```

47. What is the purpose of the `this` keyword in Java?
   - **Answer:** The `this` keyword in Java is used to refer to the current instance of the class. It is often used to distinguish instance variables from local variables when they have the same name, or to invoke the current object's method.

   ```java
   class Example {
       private int variable;

       void setVariable(int variable) {
           this.variable = variable; // Using 'this' to refer to the instance variable
       }
   }
```

48. What is the `super` keyword used for in Java?
   - **Answer:** The `super` keyword in Java is used to refer to the immediate parent class. It is often used to invoke the parent class's methods, access its fields, or call its constructor.

   ```java
   class ChildClass extends ParentClass {
       void exampleMethod() {
           super.exampleMethod(); // Invoking a method from the parent class
       }
   }
```

49. What is the difference between `ArrayList` and `LinkedList` in Java?
   - **Answer:** 
     - `ArrayList` is implemented as a dynamic array, while `LinkedList` is implemented as a doubly-linked list.
     - `ArrayList` provides faster random access and is more suitable for scenarios where elements are frequently accessed, but it may be slower for insertions and deletions.
     - `LinkedList` provides faster insertions and deletions, especially in the middle of the list, but it may be slower for random access.

   ```java
   // Example of ArrayList
   ArrayList<String> arrayList = new ArrayList<>();

   // Example of LinkedList
   LinkedList<String> linkedList = new LinkedList<>();
```

50. Explain the concept of polymorphism in Java.
   - **Answer:** Polymorphism in Java allows objects of different classes to be treated as objects of a common superclass. There are two types: compile-time polymorphism (method overloading) and runtime polymorphism (method overriding).

   ```java
   // Compile-time polymorphism (method overloading)
   class Example {
       void method(int param1) {
           // Method implementation
       }

       void method(int param1, int param2) {
           // Method implementation
       }
   }

   // Runtime polymorphism (method overriding)
   class ParentClass {
       void method() {
           // Original implementation
       }
   }

   class ChildClass extends ParentClass {
       @Override
       void method() {
           // New implementation in the subclass
       }
   }
```

## DataTypes and Variables
### Data Types
![image](https://github.com/learning-tech-stuff/java-developer/assets/16106932/aafd4fcc-9804-48e3-b4f5-43239d966e45)

#### Primitive DT
* boolean data type
* byte data type
* char data type
* short data type
* int data type
* long data type
* float data type
* double data type
![image](https://github.com/learning-tech-stuff/java-developer/assets/16106932/f7d76b13-0db5-4144-8903-81e9b0e3b8ab)

#### Non Primitive
The non-primitive data types include [Classes](https://www.javatpoint.com/object-and-class-in-java), [Interfaces](https://www.javatpoint.com/interface-in-java), and [Arrays](https://www.javatpoint.com/array-in-java).
### Variables
#### Local
A variable declared inside the body of the method is called local variable. You can use this variable only within that method and the other methods in the class aren't even aware that the variable exists.

A local variable cannot be defined with "static" keyword.
#### Instance
A variable declared inside the class but outside the body of the method, is called an instance variable. It is not declared as [static](https://www.javatpoint.com/static-keyword-in-java).

It is called an instance variable because its value is instance-specific and is not shared among instances.
#### Static
A variable that is declared as static is called a static variable. It cannot be local. You can create a single copy of the static variable and share it among all the instances of the class. Memory allocation for static variables happens only once when the class is loaded in the memory.
## Conditionals

* if statement
* if-else statement
* if-else-if ladder
* nested if statement
* switch

## Functions
[Methods](https://www.javatpoint.com/method-in-java)
## Loops
[Link](https://www.javatpoint.com/java-for-loop)
## Exception Handling
[Link](https://www.geeksforgeeks.org/exceptions-in-java/)
## DataStructures
* [Link 1](https://www.javatpoint.com/data-structure-tutorial)
* [Link 2](https://www.geeksforgeeks.org/data-structures/)
* [Repo](https://github.com/learning-tech-stuff/computer-science)
## OOP, Interfaces, Classes
### OOP
[Link])(https://www.geeksforgeeks.org/object-oriented-programming-oops-concept-in-java/)
### Interface
[Link](https://www.geeksforgeeks.org/interfaces-in-java/)
### Classes
[Link](https://www.javatpoint.com/object-and-class-in-java)
### Objects
[Link](https://www.geeksforgeeks.org/classes-objects-java/)
## Packages
[Link](https://www.javatpoint.com/package)
## Working with Files and APIs
* [Link](https://www.marcobehler.com/guides/java-files)
* [Link](https://www.javatpoint.com/java-file-class)
