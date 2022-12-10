## Importing Builtins (routes, template filters, context processors)

You can auto import routes, template filters, context processors, etc.. from a folder using:

`bigapp.import_builtins("builtins")`

See [Quick Start](https://github.com/CheeseCake87/Flask-BigApp/wiki/Quick-Start) for a better example.

Here's an example of the builtins folder structure:

```text
ProjectFolder/
├── app/
│   ├── static/...
│   ├── templates/...
│   ├── builtins/
│   │   └── index.py
│   ├── __init__.py
│   └── default.config.toml
├── venv/...
└── run.py
```

Importing builtins uses Flask's `current_app` to register the routes, here's an example of a file in the `builtins` folder:

```python
from flask import current_app
from flask import Response
from flask import render_template
from markupsafe import Markup


@current_app.template_filter('example')
def decorate_code(value: str) -> str:
    return Markup(f"The string value passed in is: {value} -> here is something after that value.")


@current_app.before_request
def before_request():
    pass


@current_app.errorhandler(404)
def request_404(error):
    return Response(error, 404)


@current_app.route("/builtin/route")
def builtin_route():
    render = "theme1/renders/builtin-route.html"
    return render_template(render)
```