## Folder Structure

The best way to use Flask-BigApp is by setting up Flask to work with Python packages (A folder that contains an `__init__.py` file)

Here's an example of a simple package folder structure:

```
ProjectFolder/
├── app/
│   ├── static/...
│   ├── templates/...
│   ├── routes/
│   │   └── index.py
│   ├── __init__.py
│   └── default.config.toml
├── venv/...
└── run.py
```

We will go over how this folder structure works.

## `run.py`

This file imports the `create_app` function from `app/__init__.py`

```python
from app import create_app

if __name__ == '__main__':
    create_app().run()
else:
    app = create_app()
```
Normally the the `__name__` method returns the name of the module. Although when Python runs a module (A `.py` file (*)) for example `python3 run.py` it renames the name of `run.py` to `__main__`. So when you do `python3 run.py` it will see that the `__name__` of the module is `__main__` and run `create_app().run()`

((*) The official definition of a module is _A module is a file containing Python definitions and statements._)

The `else` statement in here is used by wsgi HTTP servers like Gunicorn to start the app. #

For example `gunicorn -b 0.0.0.0:5000 -w 3 run:app` 

As long as you set the current working directory to where the `run.py` file is, Gunicorn will look for the `run.py` file and find the `app` object. So `run:app` translates to `run.py:create_app()`


## `app/__init__.py`

This is the main file that will handle all of our app setup. Here's a minimal example:

```python
from flask import Flask
from flask_bigapp import BigApp

bigapp = BigApp()


def create_app():
    app = Flask(__name__)
    bigapp.init_app(app)
    bigapp.import_builtins("routes")
    return app
```
The `bigapp.init_app(app)` method is initialising the current app into the `BigApp` class. This method looks for a default configuration file called `default.config.toml`, if this file doesn't exist it will create it.

You can define another configuration file by doing `bigapp.init_app(app, "other.config.toml")`. The configuration importer also supports environment variables, we will go over this soon.

`bigapp.import_builtins("routes")` is auto importing all Python modules within the `routes` folder, we only have one module in the folder called `index.py` we will come back to this in a bit.

## `app/default.config.toml`

The minimal setup of the `default.config.toml` looks like this:

```toml
[flask]
secret_key = "super-secret-key"
debug = true
testing = true
static_folder = "static"
template_folder = "templates"
```

The generated `default.config.toml` has a lot more, this is covered in [BigApp Class Configuration File](https://github.com/CheeseCake87/Flask-BigApp/wiki/Configuration-Files#bigapp-class-configuration-file).

## `app/routes/index.py`

The `bigapp.import_builtins` expects each module to have a loader function, here's an example of what the `app/routes/index.py` looks like:

```python
def loader(app):
    @app.route("/", methods=['GET'])
    def index_page():
        """
        Example index route
        """
        return "You will see this text in the browser"
```

## Adding a new module: `app/routes/my_page.py`

With the above setup, we can now add an additional module into the `app/routes` folder, in this case we add `my_page.py`. Now our folder structure looks like this:

```
ProjectFolder/
├── app/
│   ├── static/
│   ├── templates/
│   ├── routes/
│   │   ├── index.py
│   │   └── my_page.py
│   ├── __init__.py
│   └── default.config.toml
├── venv
└── run.py
```

Here's the contents of the `my_page.py` module:

```python
def loader(app):
    @app.route("/my-page", methods=['GET'])
    def my_page():
        """
        My Page Route
        """
        return "This is my page route"
```

This will now be auto imported along side the `index.py` module. You can keep adding module files and they will be auto imported.

This is the simplest setup of Flask-BigApp
