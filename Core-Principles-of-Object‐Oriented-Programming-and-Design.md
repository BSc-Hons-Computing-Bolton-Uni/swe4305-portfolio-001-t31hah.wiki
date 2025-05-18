# Object-Oriented Programming
Object Oriented Programming involves leveraging principles such as encapsulation, access control, and information hiding to protect data and control access to objects and their behaviour. Object Oriented Programming is a program that is centralised around the concept of objects. OOP is widely used throughout the various programming languages such as Java, C++ and Python. OOP is secularised via the 4 principles Modularity, Encapsulation, Abstraction and Inheritance.

A collection of principles and ideas that may be put into practice in different programming languages, OOP is not a single language. Object-oriented languages include Java, C++, C#, Python, and Smalltalk.

### Encapsulation 
Data and the procedures that manipulate it are wrapped into a single unit  using encapsulation which also limits access to the object's internal state. An object is wrapped in an encapsulating layer that hides its inner workings and reveals just a public interface for interacting with it. This prevents external code from directly modifying the object's data protecting data integrity and avoiding unforeseen negative consequences. The risk of mistakes is reduced by encapsulation by regulating data access and it is simpler to change an object's internal implementation without impacting other program components.

Advantages: 
Data Hiding: Prevents data from being accessed by unauthorised users. 
Modularity: Objects become self-sufficient and autonomous. 
Maintainability: External code that makes use of an object is not impacted by changes to the object's internal implementation. 

An example is a bank account object. The balance is a personal characteristic, and access to it is regulated via methods like deposit() and withdraw(). Outside code cannot directly change the balance instead it must utilise the specified method  which may enforce restrictions such as preventing negative balances.

### Abstraction
Abstraction is the method of making complex work easier to understand by creating classes that focus on what really matters while leaving out the wasteful parts such as useless pieces of code that have no advantage for the rest.

Abstraction emphasises the functions of an object instead of the methods it uses. It includes picking out the essential characteristics and behaviours of an object and presenting them in a class whilst keeping the complicated inner workings hidden from outer view. This approach helps developers manage complex systems by creating streamlined versions of real world things that are much easier to work with.

Advantages:
Handling Complexity - Makes complicated systems easier to understand by highlighting the key points. 
Separation - Establishes a clear distinction between how things look and how they work. 
Adaptability - Permits various ways to achieve the same basic idea.

### Inheritance
Inheritance represents a structural relationship in object-oriented programming wherein a newly defined class, termed a subclass or derived class, acquires the properties (attributes) and functionalities (methods) inherent to a pre-existing class, known as the superclass or base class. This mechanism facilitates code reusability and the establishment of hierarchical relationships between classes.

Through inheritance classes can be organised in a hierarchical structure. A subclass automatically gains the characteristics and actions of its superclass with the capability to add new ones or change the existing ones. This approach encourages the reuse of code as shared features can be defined once in a superclass and then automatically included in various subclasses. Inheritance implies a relationship of type "is-a" (for example, a "Car" falls under the category of "Vehicle").

### Polymorphism
Polymorphism refers to the capacity of an object to exhibit multiple identities. This characteristic enables objects belonging to diverse classes to be treated as instances of a shared type, typically a superclass or an interface. This facilitates a unified approach to interacting with objects that share a common ancestry or contract.

Polymorphism enhances a system's flexibility and potential for growth. It allows a singular access point to operate with a range of object types. This is often accomplished via method overriding a process where a subclass provides its own implementation for a method declared in its superclass and through the implementation of interfaces which establish a standard set of actions.

Advantages:

Adaptability - Permits code to interact with diverse object categories.
Scalability - Simplifies the integration of new classes without altering existing code structures.
Code Efficiency - Facilitates the creation of general purpose code applicable to numerous object types.

## Advantages of ObjectOriented Programming
Modularity: Objects are self isolated units combining data and actions, improving program organisation and management. Their independence reduces interdependencies simplifying development, debugging and modifications.

Reusability - The principles of inheritance and polymorphism actively foster the reuse of code. Defined classes can be utilised across multiple segments of a single program or even in entirely separate software projects. This capability substantially decreases the time needed for development and lowers the overall amount of work involved.

Maintainability: - OOP programs often exhibit better organisation and clarity which simplifies maintenance and debugging. The modular design and distinct separation of responsibilities make it easier to pinpoint and resolve errors.

Extensibility - OOP facilitates the easy addition of new functionalities to a system without altering existing code. The Open/Closed Principle promotes designing classes that can be extended to incorporate new behaviours without requiring changes to their original structure.

Scalability - OOP systems offer easier scaling through the addition of new objects and classes. The modular design simplifies the distribution of development tasks and the integration of new components.

Abstraction of Complexity - OOP enables developers to manage intricate systems by dividing them into smaller more understandable objects. This simplifies the design process and facilitates clearer reasoning about the system's behaviour.

### Object-Oriented Design (OOD)
ObjectOriented Programming provides the basic tools, but Object Oriented Design (OOD) is about thoughtfully using those tools to build software systems. OOD stresses creating designs that are well organised can be used in multiple places and are easy to keep in good working order. This involves figuring out what the key parts (objects) of a system are what each part is responsible for doing and how those parts relate to each other.

The SOLID principles represent a collection of five essential design guidelines aimed at fostering the development of resilient and easily maintainable object-oriented software.

Single Responsibility Principle (SRP): A class should be focused on a single, specific task or reason for potential alteration. This means a class should ideally handle only one job. When a class takes on multiple responsibilities, it tends to become more intricate and challenging to maintain effectively.

Open/Closed Principle (OCP): Software components (such as classes, modules, and functions) should be designed to allow for the addition of new behaviour without requiring modifications to the existing code. In essence, you should be able to extend functionality without altering the original code. Abstraction and polymorphism are frequently employed to achieve this principle.

Liskov Substitution Principle (LSP): Subordinate types should be interchangeable with their parent types without causing issues. This implies that within a class hierarchy, you should be able to use an instance of a subclass in any context where an instance of its superclass is expected, without the program malfunctioning.

Interface Segregation Principle (ISP): A client should not be compelled to rely on methods it doesn't need. This suggests that extensive interfaces should be broken down into smaller, more focused interfaces. This ensures that clients only need to implement the methods that are directly relevant to their specific requirements.

Dependency Inversion Principle (DIP):

Upper level components should not rely on lower level components. Instead, both should depend on abstractions.
Abstractions should not be contingent on specifics. Specifics should be contingent on abstractions.

Essentially, this principle advocates for dependencies to be established on abstract entities (like abstract classes or interfaces) rather than concrete implementations.

### Applying Object-Oriented Programming

Object-Oriented Programming sees extensive use across diverse software domains:

Business Software - Large business systems, such as Customer Relationship Management (CRM) and Enterprise Resource Planning (ERP) platforms frequently employ OOP languages like Java and C#.
Web Development - Numerous web development frameworks, including Spring and Django, are built upon OOP concepts.
Mobile Applications - Languages such as Java (for Android) and Swift (for iOS) are object-oriented in their design.
Game Development - OOP is utilised to represent in-game elements and their interactions with one another.
Operating Systems - Contemporary operating systems leverage the principles of OOP in their architecture.

### Conclusion
Object oriented programming stands as a fundamental pillar of contemporary software development. Its core tenets of encapsulation, abstraction, inheritance, and polymorphism offer a robust structure for developing code that is modular, reusable and easily maintained. By organising software as a set of collaborating objects OOP enables developers to represent intricate systems in a manner that is both more natural and more manageable. The embrace of OOP with well considered object oriented design principles results in software of superior quality that can be more readily updated and adapted to evolving needs.

_## References_
Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). Design patterns: Elements of reusable object-oriented software. Addison-Wesley.
Larman, C. (2004). Applying UML and patterns: An introduction to object-oriented analysis and design and iterative development. Pearson Education.
Martin, R. C. (2002). Agile software development, principles, patterns, and practices. Prentice Hall.
Booch, G., Rumbaugh, J., & Jacobson, I. (2005). The unified modeling language user guide. Pearson Education.
Oracle. (n.d.). Object-Oriented Programming Concepts. Retrieved from https://docs.oracle.com/javase/tutorial/java/oop/concepts.html


