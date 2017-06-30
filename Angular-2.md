### courses.component.ts
```javascript
import {Component} from 'angular2/core' //import component decorator from core angular module
// decorators are functions

// all decorators are prefixed by @
@Component({ 
  selector: 'courses', // specifies a CSS selector for a host html element: looks for element with tag 'courses'
  template: '<h2>Courses</h2>' // html that will be inserted into the DOM when this component's view is rendered
}) // template could also be put in a separate file
export class CoursesComponent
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