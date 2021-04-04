1. Why angular so popular
   1. No more DOM manipulation which javascript and jquery used to. Angular Takes care of it.
   2. Partial rendering will never refresh the page and gives a good experience for SPA.
   3. Use of typescript gives strong typing for developers and more maintainable code.
2. Angular Architecture
    1. Module
        1. Components
            1. View- Template
            2. Component - Class which contains business logic
            3. Both are bound to the property or event binding
        3. Services
            1. Doesn't have UI and injectable in Components.
3. SPA
   1. One HTML renders from Server
   2. Angular components get renders based on each view.
4. Angular starter app or basic app
   1. ng new myapp
5. Angular Starter flow
   1. Index.html: It has reference of app-root component. Runtime refers main.js
   2. Main.ts: It is transpired to the main.js. it has the functionality to bootstrap the main module.
   3. Main Module: The main module has app-root components and views from it will get rendered.