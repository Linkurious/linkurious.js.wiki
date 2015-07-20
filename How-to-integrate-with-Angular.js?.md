Angular.js is a web framework to build single-page applications (SPA). We propose an approach to integrate Linkurious.js into Angular.js by avoiding common pitfalls. We assume a basic understanding of Linkurious.js and you should be familiar with building applications with Angular.js.

In this approach a custom Angular directive handles Linkurious.js instantiation, event binding, and lifecycle. As Linkurious.js is responsible for the display and interaction with visualization, a layer of business services is necessary to handle operations specific to your application. A specific service handles the lifecycle of the business layer for a flexible and safe integration into the application.

This approach has been tested with Angular 1.3.17 and Linkurious 1.0.10.

## Directive

## Services