
## Importing Themes

You can register themes from a folder using:

`bigapp.import_themes("themes")  # this will import a folder with many themes`

Themes work the same as blueprints but are used for
theming and do not have the need for a config file or `__init__.py` file.

Here's an example of the folder layout of the `themes` folder:

```text
themes/
└── theme1/
    ├── static/
    │   ├── logo.png
    │   └── style.css
    └── templates/
        └── theme1/
            ├── extend/
            │   └── main.html
            ├── includes/
            │   └── footer.html
            └── macros/
                └── theme1_menu.html
```

`bigapp.import_theme("theme")  # works the same as import_themes, but imports a single theme folder`

```text
theme1/
├── static/
│   ├── logo.png
│   └── style.css
└── templates/
    └── theme1/
        ├── extend/
        │   └── main.html
        ├── includes/
        │   └── footer.html
        └── macros/
            └── theme1_menu.html
```

Here's a few examples of how you would work with themes:

**extending a template:**

```html
{% extends "theme1/extend/main.html" %}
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
<img src="{{ url_for('theme1.static', filename='logo.png') }}" alt="logo">
```

A themes main purpose is to allow blueprint templates to work with structure blocks and static files.

Say, for example you set a blueprint template to extend a structure template, you can then use the structure blocks in the blueprint template.

```jinja
{% extends "theme1/extend/main.html" %}

{% block title %}Home{% endblock %}

{% block content %}
    <h1>Home</h1>
{% endblock %}
```

`theme1/extend/main.html` file:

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