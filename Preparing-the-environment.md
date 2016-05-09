This page describes how to set up the environment, to run the Flask project template.

## Python
Unless already installed, it is necessary to install [Python](https://www.python.org/downloads/): either 2.x or 3.x.

## Preparing the Python environment
To prepare the Python environment, these two tools should be used:
* pip
* virtualenv

The first, **pip**, comes together with Python installers, and should be already installed by default in any Linux distribution.
If in doubt, run the following command in a bash / command line:
```bash
pip -V
```
This should display something like: "_pip 1.5.4 from /usr/lib/python2.7/dist-packages (python 2.7)_".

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
Virtualenv allows to create local Python environments, in order to avoid installing packages globally in the system.

For further information about virtualenv and pip, the lecture of this detailed article is recommended: [http://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/](http://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/).

## Creating the virtual environment
After the flask-three-template has been downloaded, cd into its folder using a command line, then run the command:
```bash
virtualenv env
```
This will create a new Python virtual environment inside the folder **env**. Now is possible to start installing the required modules inside this environment.

## Installing the required modules
From the command line, run the following commands from the project directory:
```bash
env/bin/pip install Flask
env/bin/pip install Flask-Babel
```

**NB**: it is important to use the pip of the newly created virtual environment, not the global one which is linked by the environment PATH variable. So, under Linux, either run "env/bin/pip", or cd into env/bin, then use "./pip". For Windows users, same concept: use the pip included in the env folder.

Any branch other than **empty-project**, require also the following dependencies:
* python-dev
* pymongo.
* pycrypto.

> Note: pycrypto requires the python-dev tools to be installed! python-dev should be installed for Python2; python3-dev for Python3

```bash
sudo apt-get install python-dev # or python3-dev, to use Python 3
env/bin/pip install pymongo
env/bin/pip install pycrypto
```

**Note for Windows users**:

Installing the Crypto package under Windows is a bit more complicated than in Linux.
The recommended solution for those who want to use Python 3.x, is to use [PyCryptoDome](https://pycryptodome.readthedocs.io/en/latest/src/introduction.html); which can be installed as a replacement of Crypto using:
```
env\Scripts\pip.exe install pycryptodome
```
Otherwise, I found that the easiest way to use Crypto with Python 2.x under Windows is to use easy_install and the package provided by voidspace.org.uk:
```bash
easy_install http://www.voidspace.org.uk/downloads/pycrypto26/pycrypto-2.6.win32-py2.7.exe
```

## MongoDB
Any branch template other than the empty-project, requires also MongoDB, in order to work right after cloning the repository on the local machine. Of course the type of database can be changed by modifying the data access layer of the project template. This instruction applies only for those users who want to test the Flask project template right after cloning/copying the repository on their local machine. To install MongoDB, please refer to its [official documentation](https://docs.mongodb.org).

## PyBabel
Any branch template other than the empty-project, requires PyBabel, in order to use the included localization strategy. PyBabel is a tool used to generate `*.mo` files from `.po` files, for localization.

To install PyBabel under Linux, a valid option is to use this command:
```bash
sudo apt-get install python-pybabel
```
For Windows users, please refer to Babel [official documentation](http://babel.pocoo.org/en/latest/installation.html).

## Finally
Finally, run the server.py file using the python from the new environment. For example, from the command line would be:
```bash
env/bin/python server.py
```
If using an IDE like PyCharm, configure your project to use the local Python environment.