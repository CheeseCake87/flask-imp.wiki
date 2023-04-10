## Database configuration

The Flask `SQLALCHEMY_DATABASE_URI` and `SQLALCHEMY_BINDS` config variables are handled by the configuration importer of Flask-BigApp.

See [BigApp Class Configuration File](https://github.com/CheeseCake87/Flask-BigApp/wiki/Configuration-Files#bigapp-class-configuration-file) on how to work with the configuration file.

`NOTE:` The only accepted types of databases are: mysql / postgresql / sqlite / oracle

Flask-BigApp will also handle any binds. Any database settings added after the database.main section, will be added as a bind.

`app/default.config.toml`
```toml
...
[database]
[database.main]
enabled = true
type = "sqlite"
database_name = "database"
location = "db"
port = ""
username = "user"
password = "password"

[database."defined_name"]
enabled = true
type = "sqlite"
database_name = "other_database"
location = "db"
port = ""
username = "user"
password = "password"
```

This is the same as the configuration:

```text
SQLALCHEMY_DATABASE_URI = 'sqlite:////absolute_app_path/db/database.db'
SQLALCHEMY_BINDS = {
    'defined_name': 'sqlite:////absolute_app_path/db/other_database.db',
}
```

## Importing Models

You can import model classes from a single file, of a folder of
model files by using the `bigapp.import_models(from_file="models.py", from_folder="models")` method.

Here's an example of how you can setup Flask-BigApp to import model classes:

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_bigapp import BigApp

bigapp = BigApp()
db = SQLAlchemy()


def create_app():
    app = Flask(__name__)
    bigapp.init_app(app)  # This will set the SQLALCHEMY_DATABASE_URI
    db.init_app(app)  # init the SQLAlchemy instance
    bigapp.import_builtins("routes")
    bigapp.import_models(from_file="models.py")
    # OR
    bigapp.import_models(from_folder="models")
    # OR
    bigapp.import_models(from_file="models.py", from_folder="models")
    return app
```

## Model Files

Here's an example of what a model file looks like:

```python
from app import db
from sqlalchemy import ForeignKey


class ExampleTable(db.Model):
    __tablename__ = "fl_example_table"
    example_id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, ForeignKey('fl_example_user.user_id'))
    thing = db.Column(db.String(256), nullable=False)
```

## Working with the model() method

The `model()` method looks up all imported model classes to remove the need to import the class from the model file.

Here's an example of how you can query using the `bigapp.model()` method:
( this assumes you have `bigapp = BigApp()` in your apps `__init__.py` file )

```python
from flask import render_template

from app import db, bigapp
from .. import bp


@bp.route("/database-example", methods=["GET"])
def database_example():

    # Load the ExampleUser class found in the import_models folder, this way saves having to import files
    example_user = bigapp.model("ExampleUser")

    user_id = 1
    result = "NULL"
    find_username = True

    # Normal query
    nq_example_user = example_user.query

    # Query class using db.session
    sq_example_user = db.session.query(example_user)

    if find_username:
        sq_example_user = sq_example_user.filter(example_user.user_id == user_id).first()
        if sq_example_user is not None:
            username = sq_example_user.username
            result = f"Session Query: Username is {username}"

        nq_example_user = nq_example_user.filter(example_user.user_id == user_id).first()
        if nq_example_user is not None:
            username = nq_example_user.username
            example_table_join = nq_example_user.rel_example_table[0].thing
            result = f"{result}, Normal Query: Username is {username} -> ExampleTable Join: {example_table_join}"

    render = "blueprint1/database-example.html"
    return render_template(render, result=result)
```

## Working with the built-in orm mixin

There is a built-in mixin for CRUD operations that you can add to your models to take away some of the work of creating these yourself. Here's how it works:


```python
from flask_bigapp.orm import CrusMixin
from app import db
from sqlalchemy import ForeignKey


class ExampleTable(db.Model, CrudMixin):
    __id_field__ = "example_id"
    __session__ = db.session

    __tablename__ = "fl_example_table"
    example_id = db.Column(db.Integer, primary_key=True)
    user_id = db.Column(db.Integer, ForeignKey('fl_example_user.user_id'))
    thing = db.Column(db.String(256), nullable=False)
```

The CrudMixin class will use the `__if_field__` and `__session__` attributes to enable easier database functionality.

Here's an example of of creating with the mixin, and using the model lookup

```python
bigapp.model("ExampleTable").create(
        values={
            "user_id": 1,
            "thing": "mixin_thing"
        }
    )
```

of course you can also import the model from whatever model folder you have.

```python
from app.models.example_table import ExampleTable

...

ExampleTable.create(
        values={
            "user_id": 1,
            "thing": "mixin_thing"
        }
    )
```

Functions available in this mixin are: `create()`, `read()`, `update()`, `delete()`
