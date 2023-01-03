
## Importing Themes

You can register themes from a folder using:

`bigapp.import_themes("themes")  # this will import a folder with many themes`

Themes work the same as blueprints but are used for
theming and do not have the need for a config file or `__init__.py` file.

Here's an example of the folder layout of the `themes` folder:

```text
app/themes/theme1/
├── builtins/
│  ├── context_processors.py
│  └── filters.py
├── config.ini
├── config.toml
├── static/
│  ├── css/
│  │  └── custom.css
│  ├── img/
│  │  └── Flask-BigApp-Logo.png
│  └── js/
│     └── main.js
└── templates/
   └── cli_created/
      ├── errors/
      │  ├── 400.html
      │  ├── 401.html
      │  ├── 403.html
      │  ├── 404.html
      │  ├── 405.html
      │  └── 500.html
      ├── extends/
      │  └── main.html
      └── includes/
         ├── footer.html
         └── menu.html
```

`bigapp.import_theme("theme")  # works the same as import_themes, but imports a single theme`


**You can generate a theme by using the cli command `flask-bigapp add-theme`**


Themes are really just blueprints without routes, and are used to place static files and extended templates in one place.

They can also support filters and context processors by placing `.py` files in the `builtins` folder, these must be under a loader function, and example shown here:

```python
def loader(app):
    from markupsafe import Markup

    @app.template_filter('example')
    def filter_(value: str) -> str:
        """
        Usage

        {{ "hello" | example }} = The string value passed in is: hello -> here is something after that value.
        """
        return Markup(f"The string value passed in is: {value} -> here is something after that value.")
```

This is an example of the `filters.py` file in the `builtins` directory

```text
app/themes/theme1/builtins/
├── context_processors.py
└── filters.py
```


Here's a few examples of how you would work with themes:

**extending a template:**

```html
{% extends "theme1/extends/main.html" %}
```

This would be placed at the top of a template file of a blueprint,
`blueprint1/templates/blueprint1/index.html` for exmaple.

**including a template:**

```html
{% include "theme1/includes/footer.html" %}
```

**including a macro:**

```html
{% import "theme1/macros/theme1_menu.html" as theme1_menu %}
```

**pulling a static file:**

```html
<img src="{{ url_for('theme1.static', filename='Flask-BigApp-Logo.png') }}" alt="logo">
```

A themes main purpose is to allow blueprint templates to work with structure blocks and static files.

Say, for example you set a blueprint template to extend a structure template, you can then use the structure blocks in the blueprint template.

```jinja
{% extends "theme1/extends/main.html" %}

{% block title %}Home{% endblock %}

{% block content %}
    <h1>Home</h1>
{% endblock %}
```

`theme1/extends/main.html` file:

```jinja
...

{% block title %}{% endblock %}

...

<body>

<div class="container">
    {% block content %}{% endblock %}
</div>

</body>

...
```

This allows for switching between themes, or working with similar structures.