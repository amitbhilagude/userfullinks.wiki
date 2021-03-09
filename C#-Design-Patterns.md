1. Strategy Pattern
    1. Most commonly used Strategy Patterns.
    2. Decouple code as much as you and avoid duplicates.
    3. This is implemented by creating an Interface and calling that interface from the method.
    4. This interface may have inherited by multiple classes so we dynamically decide which class to be invoked.
2. Singleton Pattern
    1. This pattern is used when we wish to instantiate only once throughout the application.
    2. We will have to instantiate this object with lazy loading. Instantiate when it is required.
    3. This will be implemented by the Sealed Class approach and create an instance when it is required.
         1. creating a Sealed Class so that we can't create an object of it. 
         2. Having a Private constructor.
         3. Having a Private static variable of the same object
         3. create a public static property that will return an instance of the private static variable of the same object if it does not instantiate yet.
     4. Challenge with this pattern is it is not Thread-safe e.g. If we use TPL parallel library and call this class object then it may instantiate multiple instances due to multiple executions and it may find null for each execution.
     5. Recommended way to implement singleton using Lazy<T> which is available from .Net 4.5.  
         1. Create a Sealed Class
         2. Create Private static read-only Lazy<sealedclass> _lazy= new ...
         3. Create a static private constructor(This is optional)
         4. Create public static property to return _lazy.Value
3. Command Pattern
     1. This pattern will create wrapper on top of business logic. e.g. Don't interact directly to the repository classes but create ICommand Interaface which takes care of this call.
     2. We call invoke method here and provide the command. 
     3. It will be decouple direct call

