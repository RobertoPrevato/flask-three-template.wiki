The **spa-humbular** branch contains a project template, offering: 
* server side localization strategy using Flask-Babel, .po and .mo files.
* custom server side authentication and authorization strategies, using function decorators for authorization; an implementation of membership provider and membership structures for a MongoDB
* single page application project template; using a client side technology stack freely inspired by Durandal web framework, called [Humbular](https://github.com/RobertoPrevato/Humbular)
* client side localization strategy
* client side dependency injection mechanism [R.js](https://github.com/RobertoPrevato/R.js)
* client side code organization
* dual way binding using [KnockoutJs](http://knockoutjs.com/)

This project template is a good starting point to start a Flask Single Page Application with custom authentication and authorization strategies ready to use.
The code of the provided MembershipProvider can be easily modified to adapt to specific needs, since it is organized in small files in different folders (bll, dalmongo).