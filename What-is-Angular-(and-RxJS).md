**NB! This is not a deep overview, just to enough for the workshop.**

Angular is a frontend framework. Instead of building everything from scratch you start with a set of easy to use tools and can focus on actually crating what you want/need. That's the point of angular

You write Angular in TypeScript with is JavaScript, just better in every remark. You can also just write JS in TS and it works if you want.

Angular has roughly 3 things we need to think about for now:
* Components = for displaying things
* Services = for your complex logic, and talking with the backend
* Modules = a collection of components and services

Everything you see is a component. Its a collection of UI elements with some code. It has a TypeScript file for code, a HTML file for the html and a CSS/SCSS file for styling. It can be easily reused multiple time. A component should not have any complex logic inside it.

A service handles more of the complex logic and is responsible for talking with the backend. It where you put your most important logic in your application. A service will never display anything on it own

A module is just a series of components and services strapped together. Makes it easy to separate larger parts of the website like different pages.

## Sending data into and out of components
* Send data into component using `@Input() whatToInput` in the component and `[whatToInput]="'Some text'"` in the html
* Send it to a shared service and have the component retrive it from the service

Want to learn Angular properly? We highly recommend this course: https://www.udemy.com/the-complete-guide-to-angular-2/
It’s big, but is has it all, and you are ready to develop after just the first ⅓ of the course.

## RXJS
RxJS is a library for handling streams of data, like the data from firestore, with live updates.The data is received when it's ready (using a subscription) and any changes will also be received until you unsubscribe or exit the page.
