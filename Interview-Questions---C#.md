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
     2. Events are implemented using delegates
26. System.String and System.Text.StringBuilder
     1. System.String is immutable that means every time a new object gets created and assigns new memory for modification. StringBuilder is mutable.
27. CopyTo and CloneTo
     1. CopyTo copies into an existing variable. CloneTo create a new variable.
28. Generic
     1. It is implemented for Reusable code. If we define Class<T> that we can any create any type of object. System.Generic namespace. It is better than ArrayList for optimisation
29. Finalise vs dispose
    1. Developer can dispose to free up unmanaged resources immediately. It needs to be derived from IDisposable namespace. A most common use of this is Using keyword.
    2. Finalise method will allow GC to free up unmanaged resources. It is derived from the object class. 
    3. Best practice to call Dispose as it is invoked immediately
    4. E.g. Unamanged resources DB Connection, File handler, IO operations,
30. StreamWritter, StreamReader and File
    1. StreamWritting is writing into Buffer
    2. StreamReader is reading into Buffer
    3. Manipulation with file. e.g Read, Write, open, spend etc.
31. Multithreading, System.Threading.Thread and System.Threading.Task
    1. Parallel computing
    2. Task will have return result
32. Events
     1. Events are actions or notifications. e.g. Itemadding e
     2. It is implemented using delegates
33. Synchronous and Asynchronous 
     1. Synchronous will have a single thread and it will wait until operations are completed
     2. Asynchronous method call will not wait there but perform the operation.
     3. It works differently in WebAPi if uses the async-await keyword. Where it will wait there however free up all resources until we get a response.
     3. In windows based application, it will not block the main thread so UI will be responsive
32. Deadlock
     1. Commonly happened in multithreading when threads are waiting for mode due to shared resources and they never be able to complete the task.
33. Race condition
     1. Two Threads try to access to the shared resource and modify it. It doesn't give a guarantee of which thread will have priority.
34. Thread Pooling
     1. Max or Min number of Threads are available for a particular process. It is decided on a CPU core. Primary Thread uses Thread from thread pool to created secondary,
34. Generations in GC
    1. GC Memory divided into space.
          1. Generation 0: Short-lived object with small size.
          2. Generation 1: Intermediate space between short-lived and long-lived layers.
          3. Generation 2: Long-lived object.
35. Early Binding vs Late Binding
    1. Early binding: The compiler detects the object run time and it will throw an error at compile-time itself is called early binding. e.g. Call method of a class which does not exist then compile will give you an error.
    2. Late binding: The compiler doesn't detect the object and it will be done at run time. e.g. dynamic object assigned with float value. it will be detected run time. is called late binding.
36. Way to return parameter from the function
    1. Return keyword
    2. Out keyword
    3. Ref keyword 
    4. Tuple to return multiple parameter Tuple<int, char, List<int>>
    5. Return (int, char, List<int>>
37. Extension methods
    1. Extension methods are static methods that will extend existing functionalities without modifying, deriving, and recompiling existing type.
    2. Create a Static class with a static method, which will take input as this keyword with an input parameter. e.g. string
    3. Use this extension method for string.
    4. Need to check on how to pass additional parameters here.
38. God class
    1. https://www.c-sharpcorner.com/article/god-object-a-code-smell/
    



   
     
     
   