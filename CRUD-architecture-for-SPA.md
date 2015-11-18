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

## How to login to the administrative side
In order to test the CRUD page; it is necessary to login into the administrative side. To do so, it is necessary to create an admin user, using the provided script to administer users (adminuser.py).

First, add an admin user using the script I provided:
```bash
env/bin/python adminuser.py -k test@test.com -p abc123$ -o add -r admin
```

Then navigate to the /admin/login page and try to login with the parameters used above (for example):
Email: test@test.com
Password: abc123$

At this point, the page should redirect to the the admin side of the application, where CRUD pages can be seen under Application > Users; and KingTable widgets for application messages, exceptions and sessions.

## How to define a new administrative panel
In order to implement a new administrative panel that takes advantage of the provided architecture, the following things need to be defined:

* [administrative panel model](https://github.com/RobertoPrevato/flask-three-template/wiki/CRUD-architecture-for-SPA#how-to-define-a-new-administrative-panel)
* [client side routing](https://github.com/RobertoPrevato/flask-three-template/wiki/CRUD-architecture-for-SPA#client-side-routing)
* [form template](https://github.com/RobertoPrevato/flask-three-template/wiki/CRUD-architecture-for-SPA#form-template)
* [server side routes](https://github.com/RobertoPrevato/flask-three-template/wiki/CRUD-architecture-for-SPA#server-side)

### Administrative panel model
Since the spa-humbular utilizes [Knockout](http://knockoutjs.com/) library for dual-way binding; to implement HTML views it`s basically needed to define models and html templates. To do so, the useful **extend** function from [Backbone](http://backbonejs.org/) has been adopted; to easily organize the reusable code in base instantiable objects; then extend those objects to define something like "derived classes".
> **Note**: of course, in order to follow the "last shout of the hanged man" in terms of innovation, it is possible to use a transpiler and use the EcmaScript6 Class instead. But for the sake of simplicity, the humbular project template uses plain EcmaScript5 JavaScript.

So, for example:
```js
R("base-instantiable", ["extend"], function (Extend) {
  var BaseInstantiable = function () {};
  BaseInstantiable.extend = Extend;

  _.extend(BaseInstantiable.prototype, {
      sayHello: function () {
         alert("Hello!");
      }
  });
  return BaseInstantiable;
});
```

Then, in another file a derived instantiable is defined using **extend**, possibly overriding base functions:
```js
R("more-specific-instantiable", ["base-instantiable"], function (BaseInstantiable) {
    return BaseInstantiable.extend({
        sayGoodbye: function () {
            alert("Goodbye!");
        }
    });
});
```

The spa-humbular template includes a base "model" definition, with useful methods that include support for custom events; and functions to work with Knockout. This "model" can be used effectively to define any model of your application.

The base model for administrative panels is defined with name "admin-panel"; and it can be used as a good starting point for CRUD panels.
```js
//
//  Users admin panel.
//
R("users-panel", ["admin-panel", "user-services"], function (AdminPanel, Services) {

  return AdminPanel.extend({
    id: "users-panel",
    listUrl: "#/users",
    formView: "user-form",
    editItemTitle: I.t("voc.EditUser"),
    createItemTitle: I.t("voc.CreateNewUser"),
    services: Services,
//...
```
<a href="http://ugrose.com/content/demos/humbular/images/admin-panel.png" target="_blank">
![client side routing](http://ugrose.com/content/demos/humbular/images/admin-panel.png)</a>

It should generally contain:
* default properties (that will be automatically converted to Knockout observables, in every instance of the function)
```js
    defaults: {
      data: {}, //stores the object data (for edit views; or create new)
      error: void(0),
      loading: false,
      subtemplate: "tableview",
      formtitle: ""
    },
```
* listUrl: the url at which the list is displayed (recommended: a hash route)
* formView: template id used to display the input form (both creation and edit) - of course this is not required if the object doesn't require editing or creation
* services: the object providing the functions that connect to the server side (usually, AJAX requests)
* schema: the validation schema used by the [DataEntry widget](https://github.com/RobertoPrevato/jQuery-DataEntry)
* table: the table options used by the [KingTable widget](https://github.com/RobertoPrevato/jQuery-KingTable)

```js
//
//  Services for the users admin
//
R("user-services", [], function () {
  return {
    save: function (params) {
      return $.ajax({
        url: "/admin/saveuser",
        type: "POST",
        data: JSON.stringify(params.data),
        dataType: "json",
        contentType: "application/json",
        context: params.context
      }).promise();
    },
    getDetails: function (params) {},
    getFormData: function (params) {},
   //...
```


### Client side routing
<a href="http://ugrose.com/content/demos/humbular/images/router-config.png" target="_blank">
![client side routing](http://ugrose.com/content/demos/humbular/images/router-config.png)</a>


This example shows how to define client side routes, for the administration of users.

Note how the parameters are extended with a parameter that instructs the administrative panel about what template it needs to display (e.g. list view; edit view; creation view).
```js
//
//  Router configuration for users admin
//
R("app.admin.routes", [
  "app",
  "routes",
  "users-panel"], function (app, Routes, UsersPanel) {

  _.extend(Routes, {
    "/users": {
      get: function (e, params) {
        app.go(UsersPanel, _.extend(params, {
          view: "list"
        }));
      }
    },
    "/create/user": {
      get: function (e, params) {
        app.go(UsersPanel, _.extend(params, {
          view: "creation"
        }));
      }
    },
    "/user/:id": {
      get: function (e, params) {
        app.go(UsersPanel, _.extend(params, {
          view: "edit"
        }));
      }
    },
```
The **app.go** function takes care of performing the following actions:
1. if the panel that is currently displayed is not an instance of the same type of the first parameter; it disposes it, a new instance of the model type is created and set as the current app view
2. if no panel is displayed, or if the panel that is currently displayed is an instance of the same type, and the model defines a function called "handleParams"; then this function is called, instead of creating a new instance of model.

The "__view" parameter is then read inside the common code defined for the "admin-panel" module:
```js
    handleParams: function (params) {
      if (!params) params = { __view: "list" };
      //function to use to handle url changes;
      var self = this, view = params.__view;
      if (!self.form) self.set("form", {});
      self.view = view;
      switch (view)
      {
          // ...
      }
    },
``` 

### Form template
The form template is the html template used by Knockout, to render the data entry form; for both creation forms and edit view.
For example:
```html
<div class="form-view">
  <div data-bind="dataentry">
    <h2 data-bind="text: formtitle"></h2>
    <dl>
      <dt><label for="email">{{ I.t("voc.Email") }}</label></dt>
      <dd>
        <input id="email" name="email" type="text" data-bind="value: data().email" />
      </dd>
      <!--ko if: data().id-->
      <dt><label for="banned">{{ I.t("voc.Banned") }}</label></dt>
      <dd>
        <input id="banned" name="banned" type="checkbox" data-bind="checked: data().banned" />
      </dd>
      <!--/ko-->
      <!--ko ifnot: data().id-->
      <dt><label for="password-one">{{ I.t("voc.Password") }}</label></dt>
      <dd>
        <input id="password-one" name="password-one" type="password" data-bind="value: data().passwordone" />
      </dd>
      <dt><label for="password-two">{{ I.t("voc.ConfirmPassword") }}</label></dt>
      <dd>
        <input id="password-two" name="password-two" type="password" data-bind="value: data().passwordtwo" />
      </dd>
      <!--/ko-->
      <dt><label for="roles">{{ I.t("voc.Roles") }}</label></dt>
      <dd>
        <select data-bind="options: form().roles, selectedOptions: data().roles" multiple="multiple"></select>
      </dd>
    </dl>
  </div>
  <div class="buttons">
    <button type="button" class="btn" data-bind="click: save">{{ I.t("voc.Save") }}</button>
    <button type="button" class="btn" data-bind="click: cancel">{{ I.t("voc.Cancel") }}</button>
  </div>
</div>
```
> Note: the input elements `name` property is used to define the fields validation, using the [DataEntry widget](https://github.com/RobertoPrevato/jQuery-DataEntry).

The html templates are packed inside templates.js files using the [Knight tool](https://github.com/RobertoPrevato/Knight).

### Server side
Below is an example of server side method that receives form data, to create or update an item; then a method that returns object details, given an id; finally a method that returns data to display a form (e.g. list of application supported roles).
> Note: in the create/update example, POST method is used. A more rigorous HTTP method would be PUT; for idempotent operations (i.e. the same function is used for creating a new item; or updating an existing one). But, unless you want to implement a RESTful application; POST works just fine and there is nothing bad about it.

```py
@admin.route("/admin/saveuser", methods=["POST"])
@auth(required_roles=["admin"])
def adminsaveuser():
    """Returns the list of application users"""
    data = request.get_json()
    if data is None:
        return "Missing data.", 400, {"Content-Type": "text/plain"}
    if data["id"]:
        # edit account
        success, result = app.membership.update_account(data)
    else:
        # create account
        success, result = app.membership.create_account(data)
    return json.dumps(data.__dict__)


@admin.route("/admin/getuserdetails", methods=["POST"])
@auth(required_roles=["admin"])
def admingetuserdetails():
    data = request.form
    if not data or "id" not in data:
        return "Missing id.", 400, {"Content-Type": "text/plain"}

    data = app.membership.get_account_by_id(data["id"])
    if data is None:
        return json.dumps(None)
    return json.dumps(data.__dict__)


@admin.route("/admin/getuserformdata", methods=["POST"])
@auth(required_roles=["admin"])
def admingetuserformdata():
    """
    Returns the data required to render the user form (e.g. the list of application supported roles)
    It should also contain the object data structure.
    """
    data = {
        "roles": [
            "admin",
            "superuser",
            "customer",
            "sgherro",
            "beholder"
        ] # application supported roles
    }
    return json.dumps(data)
```