### parent html
```html
<html>

 <head>
  <title> Angular 2 quickstart </title>

  <!-- 1. load libraries -->
  <script src='node_modules/angular2/bundles/angular2-polyfills.js'></script>
  <!-- and so on -->
  
  <!-- 2. configure systemjs -->
  <script>
   System.config({
    packages: {
     app: {
      format: 'register',
       defaultExtension: 'js'    
     }
    }
  ;);
  System.import('app/boot')
        .then(null, consolte.error.bind(console));
  </script>

 </head>

 <!-- 3. display the application -->
 <body>
  <my-app> Loading...</my-app>
 </body>

</html> 
```


### courses.component.ts
```javascript
// the ts extension for the parent file is because these are typescript files
// typescript is a superset of javascript (slight abuse of terminology)
import {Component} from 'angular2/core' //import component decorator from core angular module
// decorators are functions

// all decorators are prefixed by @
@Component({ 
  selector: 'courses', // specifies a CSS selector for a host html element: looks for element with tag 'courses'
  template: '<h2>Courses</h2>' // html that will be inserted into the DOM when this component's view is rendered
}) // template could also be put in a separate file
export class CoursesComponent { // define properties of components to be displayed in the template
  title: string = 'The title of the courses page'; //in typescript we can set the type of componen
}
```
### app.component.ts
```javascript
import {Component} from 'angular2/core';
import {CoursesComponent} from './courses.component'
@Component({
  selector: 'my-app',
  template: '<h1>My First Angular 2 App</h1><courses></courses>', // template for view component
  directives: [CoursesComponent] // enables angular to identify novel components used in the template
  
})
export class AppComponent { }
```