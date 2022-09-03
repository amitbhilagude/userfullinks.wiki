1. Features
   1. NullableType:  Sytem.Nullable<dataType> e.g. System.Nullable<int> a; shortform. int?
   2. Delegates: Similar to function pointer in c++. Declare delegates and pass a method which has same declarations. Call delegate object with input paramters. e.g. https://www.tutorialsteacher.com/csharp/csharp-delegates
   3. Pattern matching: Used for matching type. If condition is used for matching value however "Is" used for data type matching. Var is also type of pattern matching where value is stored based on the type.
   4. SafeDirect Memory access: In c or C++, we allocate memory and get the address and read value. Challange with this approach is we have to make sure we dellocate whenever is required and do the memory management. c# CLR overcome this issue and we will not get to know where these address gets allocated. It still possible to allocate address in c# using pointer but it is called unsafe call as we will have manage memory again.
   5. Garbage collection
   6. Exception Handeling
   7. Lambda Expression
   8. Query Syntax: Working with data source for any query
   9. Value Type and Reference Type
   10. Tuples
   11. Virtual Method: Run time it decides which methods gets called.
       1. Virtual and override keyword: Base class method will be overridden with inherited method 
       2. Abstract method: Only allowed in Abstract class. This method doesn't have any body in abstract class and it needs to be overridden by inherited class with method.
   12: Method overloading or polymorphism: Same method signature with different possible paramters
   13. Generic collections
   14. Properties and Fields: Extension of fields with get or set accessors as well option to set them read only etc.
   15. Indexers: Accessed with [] with index assigned same as array
   16. Events: Event is member that enables class or object to provide notification. E.g. Item in list collection is changed can have eventhandler defined and get notified. More details are here. https://docs.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/program-building-blocks
   17. Async-await: Tell programmer to wait until task is complete. Flow doesn't go to next statement like JavaScript but it will free up resource.
   18. Attributes: Help to attach attributes runtime .e.g Create helpattribute inherited from attribute class and use it in everywhere to display url or topic
   19. Guard Clauses: Check if the parameter exists in a function immediately. 
   20. God class/Object: Referred to many objects which causes anti-pattern and code smell.
2. OOPS
   1. Abstraction means hiding the unnecessary details from type consumers. You used Abstraction when you kept many details private in each class.
   2. Encapsulation means that a group of related properties, methods, and other members are treated as a single unit or object. You used Encapsulation when you defined classes for each of the different account types. Those classes described the behavior for that type of account. In Bankaccount examples with multiple classes
   3. Inheritance describes the ability to create new classes based on an existing class. You used Inheritance when you leveraged the implementation already created in the BankAccount class to save code
   4. Polymorphism means that you can have multiple classes that can be used interchangeably, even though each class implements the same properties or methods in different ways. You used Polymorphism when you created virtual methods that derived classes could override to create specific behavior for that account type.
  5. https://github.com/amitbhilagude/userfullinks/wiki/OOPS-Concepts
3. C# 9.0 Features
   1. Record Type: Immutable type. Internally it creates a class with all properties read-only. This is a good option if you don't want to change the value of an object. Another important feature is comparing two objects. Normal equal will compare reference however record type will compare each property
   2. Init only setters: Replacement of set in property if we wish make property as immutable type
   3. Top level setters: Reduce of line of code to one line
   4. Pattern matching enhancement
4. Asynchronous Programming
   1. C# Supports Task based Asynchronous pattern(TAP)
   2. Two Cases: Await method will allow UI to be responsive.
      1. I/O Bound Code : you await an operation that returns a Task or Task<T> inside of an async method.
      2. CPU Bound code : you await an operation that is start another background thread using Task.run so main thread will not be blocked and you can still continue.
    3. Advantages 
       1. UI is responsiveness and it will not blocked
       2. Free up threads at server side until we get response. 
       3. You can use await operation for the variable which return response that means you can still do some computation which is not dependent of this implementation.
     4. Async await can be only used if there is continuation after this and you need to wait. Else you can also return task here
5. Tasks Parallel Library
    1. Task.Run
6. ParallelExtensions
    1. Parallel.Foreach
7. How make variables Thread safe
    1. Use of thread safe collections . https://docs.microsoft.com/en-us/dotnet/standard/collections/thread-safe/
    2. Any variable is shared then put lock so that no other thread will udpate it
8. Net Framework 4 and above recommended approach to use above feature. 
9. MultiThreading concepts
   1. Context Switching: Every application has atleast one thread called Main thread and you can spin additional thread using Sytem.Threading.Thread class. When we run these application these threads run and context switching between them is managed by Operating system so neither developer nor .Net CLR has control it. Process is program unit with set instructions which is called executables and it can multiple threads to run this instructions.
   2. Thread gets created using passing method into Thread class. It has own local copy of variables as well as they can share the variable. So processes are completely isolated however Threads are can have shared resource. If any Thread has shared resources and if you wish to implement specific task by only once, it doesn't guarantee that it may work as they are quicker in milliseconds and any flag which is used to validate may not be set. The recommmnded option here is to use lock. Create lock object and use lock(object){} that means any other thread will wait until first thread releases the lock.
  3. Thread pool: It used to enqueue Thread and manage them. There is property MaxThread and MinThread. We can set them to make sure how much max thread can spin. This should be aligned with processor count. Environment.ProcessorCount will get the Count and Max Thread could set based on ProcessorCount e.g. ProcessorCount *2. Alternate option 
  4. Foreground and Background Thread: Only difference between them is Background thread will be aborted if Foreground which was initiated existed. You can set any Thread is background Thread using IsThread Property. Thread.sleep can be used to block thread for some time. If you wish wait for primary Thread until Thread completely executed then use Thread.Join
  5. Exception handling should be done at per Thread. Exception thrown by worker thread will not be caught by Main Thread
  6. Tasks: Task is similar like Thread however it has additional feature to get return from Task, do the sequential activities and so on. It require similar implementation like Thread to start, wait and so on. If you need return from Task then it needs to be defined Task<datatype> e.g. Task<string> and return variable will Result property to get the result. More important when we do async call we will have to careful to use Result here but use await.
 7. Continueation: We can have task chaining and pass result of task to another task. Task1 which is run first will have continuetionWith method which can another task and get the result of Task1
 8. Inclusive and Exclusive locks: Type of lock used for allowing only one thread to access or multiple thread to access.
 9. Thread lock and monitor class used for Inclusive locks. lock will have currly braces to define scope till which statement it needs be locked and release. Monitor has start and end method and block between them will work as thread. 
10. Nested Lock: Lock can be nested however outer lock will be decision maker when to release it. This could be scenerio that each method has own locks and they get called from another method which also have a lock.
11. Deadlock: Situation where thread is blocked with lock and there is no way to exist. This situation happened for scenario like Nestedlock is used multiple Threads.
12. ReaderAndWriteLock: Set read lock or write lock. you can set this and release it.
13. Mutex: This is signalling mechansim and it will acquire by specific thread and work on task
14. Semaphore: semaphone is extension where same task can be splitted into mulitple threads.
15. Mutex vs Semaphore examples

Consider the standard producer-consumer problem. Assume, we have a buffer of 4096 byte length. A producer thread collects the data and writes it to the buffer. A consumer thread processes the collected data from the buffer. Objective is, both the threads should not run at the same time.

Using Mutex:

A mutex provides mutual exclusion, either producer or consumer can have the key (mutex) and proceed with their work. As long as the buffer is filled by producer, the consumer needs to wait, and vice versa.

At any point of time, only one thread can work with the entire buffer. The concept can be generalized using semaphore.

Using Semaphore:

A semaphore is a generalized mutex. In lieu of single buffer, we can split the 4 KB buffer into four 1 KB buffers (identical resources). A semaphore can be associated with these four buffers. The consumer and producer can work on different buffers at the same time.


 

   



 

 
