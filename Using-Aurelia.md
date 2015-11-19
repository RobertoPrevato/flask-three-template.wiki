The spa-aurelia project template has been created modifying the official Aurelia navigation-app template, and includes:
* Gulp task to watch files for changes, and _transpile_ EcmaScript6 source code into EcmaScript5 code
* Separation of the source code from the generated code: in this template, the EcmaScript 6 source code is contained in /app/aurealia/src/, while the generated EcmaScript5 code is deployed inside /app/static/scripts.

The pros of this approach, is that the EcmaScript6 source code is clearly separated from the public EcmaScript5 code; the cons is that npm install need to be run in both folders:
/app/aurelia
/app/static

## Required software:
* git 
* [NodeJs](https://nodejs.org/)
* [Gulp task runner](http://gulpjs.com/)
* [jspm](http://jspm.io/)

```bash
sudo npm install -g gulp
sudo npm install -g jspm
```

## Resolving dependencies
First, it is necessary to run the commands to install npm and jspm packages:
* cd into /app/aurelia
* npm install
* cd into /app/static
* npm install
* jspm install -y

> Note: sometimes, jspm gives error because its cache must be cleared. In this case; try to run: **jspm cc** and then again, **jspm install -y**

## Transpilation
The spa-aurelia template is using babel, for transpilation.