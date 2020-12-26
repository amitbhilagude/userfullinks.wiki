1. Overview
   1. Component
      1. Split the entire page with different Unit that can render and operate independently. E.g. Web Page will have Header, Footer, Left Pane, and Body and all can have different components. In a Typical Vanilla script model like Javascript and Jquery, you typically have Script and HTML tags separately however components will have Html and script. 
      2. To render that component into Html it needs to have a tag defined which is called a Selector.
         Angular Module	
      3. Angular Application will have nested components and it builds as a component Tree. It has a default main component called Root components and all components will be considered as child components. Similarly, each component can have nested components like the body that will have some units.
        a. Details about statup components 
2. Index.html
		a. Start up file
3. Components
     Each component has @componet and Class
   1. Class
         1. Properties and Methods 
   2. Decorator
         1. @components 
              1) Selector: Name used for registering component in html
              2) Viewhtml
              3) StyleUrls


4. Setup sample application
        1. Pluralsight sample application 
5. Interoperability 
                a. One way binding from components class to directive
		b. Ng if
		c. Ng for for vs Ng for In
6. Event handling 
7. Two ways binding using ngmodel
8. Pipe
9. Interface
            Feature of typescript, used for strong typing
10. StyleUrls: 
               An array can have multiple style files path or inline css array. Limited to components
11. Lifecycle Hooks
              define interface, import angular component and define method
12. Custom pipes or data transformation under components
13. Nested components
      1. pass data to nested components @inputs and get data back to container components @output
14. Service
       Dependency injection using at root or component level using import
15. Observable and Subscribe method for async API call
16. Routing 
      1. url based
      2. (#)type routing

	
