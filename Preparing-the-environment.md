This page describes how to set up the environment, to run the Flask project template.

## Python
Unless already installed, it is necessary to install [Python](https://www.python.org/downloads/): either 2.x or 3.x is fine.

## Preparing the Python environment
To prepare the Python environment, these two tools should be used:
* pip
* virtualenv
The first, **pip**, comes together with Python installers, and should be already installed by default in any Linux distribution.
If in doubt, run the following command in a bash / command line:
```bash
pip -V
```
Should display something like: "_pip 1.5.4 from /usr/lib/python2.7/dist-packages (python 2.7)_".

The second, **virtualenv**, is a useful tool to create Python virtual environments. 
If virtualenv is not installed, it should be installed from a command line this way:
Linux:
```bash
$ sudo pip install virtualenv
```
Windows:
```bash
  pip install virtualenv
```
Virtualenv allows to create local Python environments, in order to not install packages globally in the system.

For further information about virtualenv and pip, the lecture of this detailed article is recommended: [http://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/](http://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/).

## Creating the virtual environment
After the flask-three-template has been downloaded, cd into its folder using a command line, then run the command:
```bash
virtualenv env
```
This will create a new Python virtual environment inside the folder **env**. Now is possible to start installing the required modules inside this environment.

* Python.
* [Flask](http://flask.pocoo.org/).
* [Flask-Babel](https://pythonhosted.org/Flask-Babel/).
* pymongo.
* pycrypto.