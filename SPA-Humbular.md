The **spa-humbular** branch contains a Single Page Application project template, offering: 
* server side localization strategy using Flask-Babel, .po and .mo files.
* custom server side authentication and authorization strategies, using function decorators for authorization; an implementation of membership provider and membership structures for a MongoDB
* single page application project template; using a client side technology stack freely inspired by Durandal web framework, called [Humbular](https://github.com/RobertoPrevato/Humbular)
* client side localization strategy
* client side dependency injection mechanism
* client side code organization
* login panel for the administrative side
* [users administration script](https://github.com/RobertoPrevato/flask-three-template/wiki/Users-management)

This project template is a good starting point to start a Flask Single Page Application with custom authentication and authorization strategies ready to use.
The code of the provided MembershipProvider can be easily modified to adapt to specific needs, since it is organized in small files in different folders (bll, dalmongo).

## Admin login panel
The provided login panel can be used, with basic authentication, to login to the administrative area ("/admin"). 

![admin-login-panel](http://ugrose.com/content/demos/humbular/images/admin-login-panel.png)

In order to be able to perform login with a user, it is necessary to add a user to the application, using the provided users management script (adminuser.py). The script is a small console application using argparse module, therefore it contains an help.
