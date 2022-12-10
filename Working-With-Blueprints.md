## Importing Blueprints

You can auto import blueprints using:

`bigapp.import_blueprints("blueprints")`

`app/__init__.py`

```python
from flask import Flask
from flask_bigapp import BigApp

bigapp = BigApp()


def create_app():
    main = Flask(__name__)
    bigapp.init_app(main)
    bigapp.import_builtins("routes")
    bigapp.import_blueprints("blueprints")
    return main
```


The `blueprints` folder should sit like this in the app folder:

```
ProjectFolder/
├── app/
│   ├── blueprints/ <=
│   ├── static/
│   ├── templates/
│   ├── routes/
│   ├── __init__.py
│   └── default.config.toml
├── venv
└── run.py
```

The shape of your folder to import blueprints from should look like this:


```text
blueprints/
├── blueprint1/
│   ├── routes/
│   │   └── index.py
│   ├── static/
│   ├── templates/
│   │   └── blueprint1/
│   │       └── index.html
│   ├── __init__.py
│   └── config.toml
└── another_blueprint/
    ├── routes/
    │   └── index.py
    ├── static/
    ├── templates/
    │   └── another_blueprint/
    │       └── index.html
    ├── __init__.py
    └── config.toml
```

In the above we are nesting all templates under a folder with the same name as the blueprint. This is a workaround to allow you to have template files with the
same names in different blueprint folders.

Blueprints require a config file to configure their settings. The config file should look like this:

```toml
enabled = "yes"

[settings]
url_prefix = "/"
template_folder = "templates"
static_folder = "static"
static_url_path = "/blueprint1/static"

[session]
var_in_session = "this can be loaded using bp.init_session()"
permissions = ["this", "that"]
logged_in = true
not_logged_in = false
```

`NEW IN 1.3.*`
Blueprint config.toml can also look like this:

```toml
enabled = "yes"
url_prefix = "/"

[session]
var_in_session = "this can be loaded using bp.init_session()"
permissions = ["this", "that"]
logged_in = true
not_logged_in = false
```

Using this method, bigapp will automatically look for and create the following folder structure:

```
blueprint1/
├── templates/ <- creates if not found/
│   └── blueprint1/ <- creates if not found
└── static/ <- creates if not found
```

The session section can be initialised using the `bp.init_session()` method. This places the values into the Flask session -> `from flask import session`

Here's an example of what your blueprints `__init__.py` file should look like:

```python
from flask_bigapp import Blueprint

bp = Blueprint(__name__, "config.toml")

bp.import_routes("routes")


@bp.before_app_request
def before_app_request():
    bp.init_session()


@bp.after_app_request
def after_app_request(response):
    return response
```

Flask-BigApp inherits from Flask's Blueprint class in order to load from the config file. In the example above it states the config file name, however you can
omit this as it defaults to `config.toml`. Of course, you can specify your own config file name.

`bp.import_routes("routes")` method works much the same as `bigapp.import_builtins` except it is scoped to work with the blueprint object.

Here's an example of `routes/index.py`

```python
from flask import render_template

from .. import bp


@bp.route("/", methods=["GET"])
def index():
    render = bp.tmpl("index.html")

    return render_template(render)
```

The `bp.tmpl` method just decorates the string with the name of the blueprint, changing `"index.html"` to `"blueprint1/index.html"`.

Of course this only works if your templates are nested under a folder with the same name as your blueprint, however it does make it possible to change the
blueprint name later and not have to worry about search and replace.

## Importing Nested Blueprints

You can import nested blueprints from within a blueprint. Say our folder structure currently looks like this:

```text
blueprints/
└── blueprint1/
    ├── routes/...
    ├── static/...
    ├── templates/...
    ├── __init__.py
    └── config.toml
```

We can add a nested blueprint to the folder by doing the following:

```text
blueprints/
└── blueprint1/
    ├── nested_blueprint/
    │   ├── routes/
    │   │   └── index.py
    │   ├── static/
    │   ├── templates/
    │   │   └── nested_blueprint/
    │   │       └── index.html
    │   ├── __init__.py
    │   └── config.toml
    ├── routes/...
    ├── static/...
    ├── templates/...
    ├── __init__.py
    └── config.toml
```

You then import the nested blueprint in the parent blueprint's `__init__.py` file:

```python
# blueprint1's __init__.py file

from flask_bigapp import Blueprint

bp = Blueprint(__name__, "config.toml")

bp.import_routes("routes")
bp.import_nested_blueprint("nested_blueprint")


@bp.before_app_request
def before_app_request():
    bp.init_session()


@bp.after_app_request
def after_app_request(response):
    return response
```

This will now allow for using url_for like this:

`url_for("blueprint1.nested_blueprint.index")`

## Importing multiple nested blueprints

You can import multiple nested blueprints by placing the nested blueprints in a folder, here's an example folder structure:

```text
blueprints/
└── blueprint1/
    ├── nested_blueprints/
    │   ├── nested_blueprint1/
    │   │   ├── routes/...
    │   │   ├── static/...
    │   │   ├── templates/...
    │   │   ├── __init__.py
    │   │   └── config.toml
    │   └── nested_blueprint2/
    │       ├── routes/...
    │       ├── static/...
    │       ├── templates/...
    │       ├── __init__.py
    │       └── config.toml
    ├── routes/
    ├── static/
    ├── templates/
    ├── __init__.py
    └── config.toml
```

You then import the nested blueprints in the parent blueprint's `__init__.py` file:

```python
# blueprint1's __init__.py file

from flask_bigapp import Blueprint

bp = Blueprint(__name__, "config.toml")

bp.import_routes("routes")
# bp.import_nested_blueprint("nested_blueprint")
bp.import_nested_blueprints("nested_blueprints")


@bp.before_app_request
def before_app_request():
    bp.init_session()


@bp.after_app_request
def after_app_request(response):
    return response
```

## Creating a Blueprint via the CLI (NEW, BETA Feature)

You can create a blueprint via the CLI using:

`python3 -m flask_bigapp --add-bp-in "app/blueprints" --called "new_blueprint"`

This will create a new blueprint called `new_blueprint` and place it in the folder you specified. It creates the following folder structure:

```text
blueprints/
└── new_blueprint/
    ├── routes/
    │   └── index.py
    ├── templates/
    │   └── new_blueprint/
    │       └── index.html
    ├── static/
    ├── __init__.py
    └── config.toml
```
