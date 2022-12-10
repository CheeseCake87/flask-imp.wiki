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

`run.py`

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

The `else` statement in here is used by wsgi HTTP servers like Gunicorn to start the app. For example `gunicorn -b 0.0.0.0:5000 -w 3 run:app` As long as you set the current working directory to where the `run.py` file is, Gunicorn will look for the `run.py` file and find the `app` object. So `run:app` translates to `run.py:create_app()`


`app/__init__.py`

This is the main file that will handle all of our app setup. Here's a minimal example of how it should look:
```python
from flask import Flask
from flask_bigapp import BigApp

bigapp = BigApp()


def create_app():
    main = Flask(__name__)
    bigapp.init_app(main)
    bigapp.import_builtins("routes")
    return main
```