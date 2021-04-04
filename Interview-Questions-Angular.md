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
6. Metadata
   1. Metadata in angular is to inform Angular on how to proceed.
   2. It has annotations like @ e.g. @Ngmodule, @component, @injectable. These annotations are called Decorator.
7. Constructor vs ngOninit
   1. Constructor is from typescript concept and it gets called when an object gets initialised,
   2. ngonit is an angular page hook life cycle. In terms of flow constructor gets called and the ngonit when the component gets rendered. Any property you want to access from view then it needs to defined in a ngonit.
8. Angular Page hook life cycle
   1. Similar to .net where every angular component has life cycle events.
   2. They are categorised into 2 based. First time and any change sin UI. ngonit for first time. ngchanges is for any UI level updates.
9. Angular Directive
   1. Anything tag added in UI is directive e.g. Ngif, nogfor etc. They are used to manipulate DOM elements
   2. Three types
      1. Structural Directive: It used to change the structure DOm e.g. Ngfor going to add additional HTML tags in dom
      2. Behaviour Directive: It used change the behaviour of directive e.g. ng-hide will hide the dom
      3. Componenet directive: Custom directive created for angular. e.g. Usercontrol
  