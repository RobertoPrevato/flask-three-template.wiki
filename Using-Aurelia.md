The project template for Flask Aurelia applications includes:
* Gulp task to watch files for changes, and _transpile_ EcmaScript6 source code into EcmaScript5 code, deployed inside the /static/scripts folder
* Separation of the source code from the generated code

The pros of this approach, is that the EcmaScript6 source code is clearly separated from the public, EcmaScript5 code; the cons is that npm install command need to be run in both folders:
/app/aurelia
/app/static

## Transpilation
The spa-aurelia template is using babel, for transpilation.