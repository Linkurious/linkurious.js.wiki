If you develop a sigma.js plugin and want to test its integration into your application before publishing it, forget about copying files and use npm or bower link instead.

````bash
cd path/to/sigma.js
bower link
cd path/to/myapp
bower link sigma.js
````

The content of the sigma.js repository will be automatically added as a dependency of your application and synchronized.