1. Difference between public, static and Void
   1. Public is an access modifier that is used for class, method, properties, and variables. That specific area is accessible publicly.
2. C# Features
   1. Programming Langauge used for building different types of applications Web, Mobile, and Windows. It is OOP Langauge. It has many great features like GC, CLR, etc.
3. Types of comments in C#
   1. Three types. Single line(//), multiple line(/*) or xmll (///)
4. C# Internal flow or code compilation process
   1. Compile the code using compiler->Create an assembly -> Load that assembly in CLR -> Execute it in CLR
5. Access Modifier
   1. Private, Public, Protected, Internal, Internal Protected: Internal means within the assembly, protected means in the inherited class.
6. Passing parameter to the method
   1. Call by value, call by reference, and out parameter.  Out parameter is used when you want to return multiple returns.
7. Finally and Finalize
   1. Finally gets executed irrespective of catch. Finalise is used in GC to deallocate unmanaged code by the user.
8. Managed and UnManaged code
   1. Code written in .Net Framework called managed code. Code written in another language like c++ is called unmanaged code.
9. Abstract class
   1. We can't create an instance of Abstract but we can inherit it. Methods that have defined as Abstract keyword in Abstract doesn't have implementation but we need to forcefully implement using override keyword.
10. Sealed Class
    1. We can't inherit this class. We can create an instance of this object.
11. Partial class
     1. We can split the class into multiple class
12. OOPS concept
     1. Inheritance, Polymorphism, Abstractions, and Encapsulations
13. Method overriding and Method overloading
     1. Method with the same name and different input parameters is called overloading. The method with the same name and different implementation is called overriding. 
14. StreamReader and StreamWritter
      1. Part of System.IO namespace. The reader is used to read data and the writer is used to write data.
15. Class vs Struct
       1. Class is a reference type and struct is a value type.
16. Difference between Virtual and abstract
       1. Both methods will be used to override it into inherit class. The virtual method will have method implementation however abstract doesn't have.
17. Using Keyword
      1. Used in two ways. Importing namespace or defined scope object which is inherited from System.Idisposal object.
18. Escape sequence characters
      1. Special characters in C# to identify if it new line/n or tab /t or space etc.
19. Boxing and UnBoxing
     1. Boxing: Conversion to value type to reference type. e.g. int i= 1-; object o= (object) i. and converting same reference to value type is unboxing.
20. Array and ArrayList data structure
     1. Fixed size data structure of the same type in an array. ArrayList is a dynamic data structure.
21. Linked List
     1. Dynamic data structure of the same type 
22. Interface
     1. Contains the only declaration. It is an abstract concept and exposes only the method which is required. all declaration is public.
23. Serialzation and Deserilization
     1. Conversion of an object into binary format .e.g XML, string, binary or SOAP, and vice-versa.
24. Parsing
     1. Conversion of string into another data type. e.g. Int.Parse("1") or DateTime.Parse("dataformat");
25. Delegate
     1. It is basically a function pointer. You can pass function reference as the input parameter. It is defined using the Delegate keyword.
     
   