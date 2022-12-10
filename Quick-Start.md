The best way to use Flask-BigApp is by setting up Flask to work with Python packages (A folder that contains an `__init__.py` file)

Here's an example of the package folder structure:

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
    wsgi = create_app()
```
