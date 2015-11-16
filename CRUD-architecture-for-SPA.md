The branch **spa-humbular** includes a strategy to implement SPA administrative sides with CRUD functionalities.
As a working example, the user management feature has been used.

<a href="http://ugrose.com/content/demos/humbular/images/crud-architecture.gif" target="_blank">
![crud-architecture](http://ugrose.com/content/demos/humbular/images/crud-architecture.gif)</a>

It includes:
* a strategy to define client side routing; services; models and templates
* integration of the [KingTable](https://github.com/RobertoPrevato/jQuery-KingTable) widget to create administrative tables
* integration of the [DataEntry](https://github.com/RobertoPrevato/jQuery-DataEntry) widget to implement forms validation
* error handling strategy
* logic to display preloaders
* localization strategy

## How to define a new administrative panel
The following things need to be defined, in order to implement a new administrative panel that takes advantage of the provided architecture:

* administrative panel model
* form template
* client side routing
* server side routes; bll and dal code

(work in progress...)

### Client side routing
<a href="http://ugrose.com/content/demos/humbular/images/router-config.png" target="_blank">
![client side routing](http://ugrose.com/content/demos/humbular/images/router-config.png)</a>