The **master** branch contains a project template, offering: 
* server side localization strategy using Flask-Babel, .po and .mo files.
* custom server side authentication and authorization strategies, using function decorators for authorization; an implementation of membership provider and membership structures for a MongoDB
* [users administration script](https://github.com/RobertoPrevato/flask-three-template/wiki/Users-management)

<img src="http://ugrose.com/ug.png" width="300" height="300" alt="UgRoslein" title="UgRoslein - ugrose.com" align="right" />
This project template is a good starting point to start a Flask web application with custom authentication and authorization strategies ready to use.
The code of the provided MembershipProvider can be easily modified to adapt to specific needs, since it is organized in small files in different folders (bll, dalmongo).
If it is desired to use other modules for authentication, like Flask-Login or Flask-Principal; then is recommended to start from an empty-project and modify it adding the required modules.
<img src="http://ugrose.com/ug.png" width="300" height="300" alt="UgRoslein" title="UgRoslein - ugrose.com" align="right" />