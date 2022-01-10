1. Story (Use case diagram)
   1. Map each User story with the dependency and Actors. Actors are roles here.
   2. Each story added into a rounded circle. If there is dependency then both are connected with a dotted arrow.
   3. Arrow point to the next sequence of dependency. <<requires>> to be added on the dotted arrow to explain dependency.

2. Activity Digrams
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
5. Inheritance Relationship Diagram
   1. Represents inheritance with multiple notations
6. State Diagram
   


  
   