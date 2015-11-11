The master and spa-humbular branches include a users management script (adminuser.py) to add, delete, set users roles.
It is using the same persistance layer defined by application configuration. So, for example, if a MongoDB is used (currently the only provided implementation), users are added to the application database, as per configuration file.

In the examples below, it is assumed that the development environment, including all the required modules, has been set up, like described in the [dedicated wiki page](https://github.com/RobertoPrevato/flask-three-template/wiki/Preparing-the-environment).

## Adding a user
```bash
env/bin/python adminuser.py -k roberto.prevato@gmail.com -p your_pa$$word -o add
```

## Deleting a user
```bash
env/bin/python adminuser.py -k roberto.prevato@gmail.com -o delete
```

## Setting user roles
```bash
env/bin/python adminuser.py -k roberto.prevato@gmail.com -o setroles -r admin exampleOne exampleTwo
```