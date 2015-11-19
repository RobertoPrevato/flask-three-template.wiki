The **spa-aurelia** project template has been created modifying the official Aurelia navigation-app template, and includes:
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
* sudo npm install
* cd into /app/static
* sudo npm install
* sudo jspm install -y

Some dependencies require a connection to GitHub (this was a decision from Aurelia team); and therefore may require GitHub credentials, because of its download limit. 

> Note: Windows users may need to install the npm packages using the Git bash, if they installed git using the git-scm installer with default settings.

> Note: sometimes, jspm gives error because its cache must be cleared. In this case; try to run: **jspm cc** and then again, **jspm install -y**

<img src="http://ugrose.com/content/demos/flask/npm-install.png" title="npm install" />
_The npm packages are installed properly_

## Starting the application server
When all dependencies are installed, cd into /app/aurelia and run this command:
```bash
gulp watch
```
<img src="http://ugrose.com/content/demos/flask/gulp-watch.png" title="Gulp watch" />

If gulp is running properly, it should diplay an information about serving files in localhost:9000, or a similar port. This will generate the EcmaScript5 code into /static/script, and start monitoring source code inside /app/aurelia/src for changes.

At this point, is possible to run also the Flask server, and visit the application that makes use of Aurelia:
```bash
env/bin/python server.py
```

## Aurelia official documentation
Refer to the official [Aurelia documentation](http://aurelia.io/docs.html#/aurelia/framework/latest/doc/article/getting-started), for more information about how to use Aurelia.