1. Story (Use case diagram)
   1. Map each User story with the dependency and Actors. Actors are roles here.
   2. Each story added into a rounded circle. If there is dependency then both are connected with a dotted arrow.
   3. Arrow point to the next sequence of dependency. <<requires>> to be added on the dotted arrow to explain dependency.

2. Activity Digrams (Looks similar to flow chart)
   1. All activities need to be captured
   2. Start the flow with a full-filled circle dot.
   3. Add the activity into round circle
   4. There are parallel activities going on and it needs to finish before going to the next flow then add two lines above and below the parallel activity
   5. If the activity has an external dependency. Use Rectangle which has an angular bracket pointer
   6. If activity splits to the multiple activities into flow use diamond
   7. End the activity with a circle with the inner circle as a full-filled dot.
3. Sequence Diagram
   1. Sequence diagram is used to draw the flow between objects.
   2. Each object will be mentioned on top with a vertical dotted line as a boundary. It can be overlapped if there is async or threading.
   3. Boundry will have object lifetime or activation by adding a vertical bar.
   4. Arrow between two objects is flow between them and dotted object represents return arrow.
   5. Any objects passed or return between object is mentioned in arrow.
4. Class Diagram
   1. Represents the class name, properties, and methods in one card.
   2. Shows the relationships between these classes. e.g. Class A is used by Class B as a list then it will be one too many relationships.
   3. Each class is defined as box which contains three parts
       1. Class Name
       2. Attributes : Each property in attribute is defined as <symbol> propertyname:Type e.g. + Id:int. Possible symbols are - private, + public, 
(#) protected,  (~)internal
       3. Methods: Each property in method defined as <symbol> methodName(Type):returntype e.g + getData(int):int
    4. Relationships
       1. Associations: If there is a relations ship between two classes e.g. Class Student and class Course, then Student chooses the course is association. This is denoted by a solid line and Lable e.g. chooses. has an etc. There is an arrow on how to read this diagram. The student chooses the course then it should right arrow towers the course class. It can have below types
          1. Aggregate: It is loosely coupled where two classes are independent are there are no impacts if the stated class is deleted. Its status with hollow diamond. They can live without others.
           2. Composition: it is highly coupled where one class is dependent on another stated with solid diamond. It will have primary -foreign key relationship.
       2. Inheritance: Used for parent and child relationships. It is shown by connecting opposite T with arrow towards the parent. If any of the class is abstract then it shown in the << name >>
       3. Association Class: It is used to represent many to many to the relationship between classes and it is represented by another class with dotted line,
       4. Dependency Relationship: Used for dependency relationships
       5. Always keep minimal information. VIdeo details are here. https://www.youtube.com/watch?v=iLsJ0Ix_dho
          
5. Inheritance Relationship Diagram
   1. Represents inheritance with multiple notations
6. State Diagram
   


  
   