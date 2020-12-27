1. Overview
   1. Component
      1. Split the entire page with different Unit that can render and operate independently. E.g. Web Page will have Header, Footer, Left Pane, and Body and all can have different components. In a Typical Vanilla script model like Javascript and Jquery, you typically have Script and HTML tags separately however components will have Html and script. 
      2. To render that component into Html it needs to have a tag defined which is called a Selector.
         Angular Module	
      3. Angular Application will have nested components and it builds as a component Tree. It has a default main component called Root components and all components will be considered as child components. Similarly, each component can have nested components like the body that will have some units.
      4. Angular Evaluate {{ }} value within HTML. This expression can have members of components, arithmetic or call method. More important is Function will get called if any member gets changed in a {{}}.
      5. *ngFor will be used for repeating the DOM element. *ngIf is used to render DOM if the condition becomes true. The difference between *ngIf and style display none is first will never create DOM element and second will have HTML but it is hidden.
      6. Input will be passed to the component similar like attribute e.g. <my-components Name="Test"></my-components>. This will be set into component class using @input member name: type. This value will be set only after components are initialized so it will be empty if you try to use it in the constructor. You can set this in the onInit method.
   2. Setup Dev Environment
       1. Node JS: Running Javascript locally, Setup dev environment. It will also have npm installed to fetch npm package
       2. VS Code: IDE
       3. Angular CLI: Command npm install @angular/cli. All commands of cli start with ng. e.g ng -v
   3. Folder Structure
        1. Creating a new project in Angular will have a different folder structure.
        2. Src: Where all code is written
              1. Components created under will have four files.
                 1. HTML: To render html
                 2. Typescript: Business logic
                 3. CSS: Stylesheet
                 4. spec.ts: Unit testing
        3. ng_modules: Where all dependencies are installed
        4. e2e: Used for an end to end testing
        5. Package.json: It has all dependencies. Angular dependencies are started with @angular and angular version will be available there.Run a project: command for running a project is ng serve. This will create an http server and host your angular application into that. It will create a URL for you to test that application.
        6. Index.html: Start up file
		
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

	
