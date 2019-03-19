**NB! This is not a deep overview, just to enough for the workshop.**

Angular is a frontend framework. Instead of building everything from scratch you start with a set of easy to use tools and can focus on actually crating what you want/need. That's the point of angular

You write Angular in TypeScript with is JavaScript, just better in every remark. You can also just write JS in TS and it works if you want.

Angular has just a few things we need to think about for now:
* Components = for displaying things
* Modules = a collection of components, and other stuff we don't cover

Everything you see is a component. It's a collection of UI elements with some code. It has a TypeScript file for code, a HTML file for the html and a CSS/SCSS file for styling. It can be easily reused multiple time. A component should not have any complex logic inside it (But for this workshop we will break this rule a bit).

A module is just a series of components and other stuff we don't cover, strapped together. This makes it easy to separate larger parts of the website like different pages, and reuse parts of pages on other pages.

## Sending data into and out of components
* Send data into component using `@Input() whatToInput` in the component and `[whatToInput]="'Some text'"` in the html

Want to learn Angular properly? We highly recommend this course: https://www.udemy.com/the-complete-guide-to-angular-2/
It’s big, but it has it all, and you are ready to develop after just the first ⅓ of the course.

## RXJS
RxJS is a library for handling streams of data, like the data from firestore, with live updates.The data is received when it's ready (using a subscription) and any changes will also be received until you unsubscribe or exit the page.
