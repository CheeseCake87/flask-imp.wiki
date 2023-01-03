## BigApp Class Configuration File

A toml config file is required to sit next to your app's `__init__.py` file. 

This config file defaults to `default.config.toml`

If Flask-BigApp is unable to find the `default.config.toml` file, it will create one.

To change the config file do: `bigapp.init_app(main, "other.config.toml")`

You can also set the config file by setting the `BA_CONFIG` environment variable.
For example: (in terminal (linux)) `export BA_CONFIG=production.config.toml`

The generated configuration file `default.config.toml` file looks like this:

```toml
# Updates the Flask app config with the variables below.
# If any variable below does not exist in the standard Flask env vars it is created and will be accessible using
# app.config["YOUR_VAR_NAME"]. All variables defined below will be capitalised when imported.

[flask]
APP_NAME = "app"
VERSION = "0.0.1"
SECRET_KEY = "changeme"
DEBUG = true
TESTING = true
SESSION_TIME = 480
ERROR_404_HELP = true
SQLALCHEMY_TRACK_MODIFICATIONS = false
EXPLAIN_TEMPLATE_LOADING = false

# [database.main] is loaded as SQLALCHEMY_DATABASE_URI
# type = mysql / postgresql / sqlite
# if type = sqlite, config parser will ignore username and password
[database]

    [database.main]
    enabled = true
    type = "sqlite"
    database_name = "database"
    location = "db"
    port = ""
    username = "user"
    password = "password"
```

You can also use environment variables markers in the config file, here's an example:

```toml
# Updates the Flask app config with the variables below.
# If any variable below does not exist in the standard Flask env vars it is created and will be accessible using
# current_app.config["YOUR_VAR_NAME"] or of course, app.config["YOUR_VAR_NAME"] if you are not using app factory.

[flask]
...
SECRET_KEY = "<SECRET_KEY>"
DEBUG = "<DEBUG>"
...
RANDOM_VALUE = "<TAGS_CAN_BE_ANYTHING>"
```

Now if you set environment variables that are included in the tags, Flask-BigApp will replace them with the values.
Here's an example of setting environment variables in linux:

`export SECRET_KEY="super-secret-env-key"` and `export DEBUG=True`

The environment variables to pass in are defined in the config file, have a look at `random_value`.
To set this we will need to do: `export TAGS_CAN_BE_ANYTHING="what we put here will be the new value"`

`NOTE:` The only accepted types of databases are: mysql / postgresql / sqlite / oracle

Flask-BigApp will also handle any binds. Any database settings added after the database.main section, will be added as a bind.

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

## Blueprint Configuration File

Blueprints require a config file to configure their settings, this config file must be beside the `__init__.py` module and be called `config.toml`

See the Importing Blueprints page.

The config file should look like this:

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

## Theme Configuration File

Themes require a config file to configure their settings, this config file must be beside their root directory and be called `config.toml`

See the Working With Themes page.

The config file should look like this:

```toml
enabled = "yes"
static_folder = "static"
static_url_path = "/theme/static"
```
