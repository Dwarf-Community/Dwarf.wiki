This tutorial will guide you through every step of building a new Dwarf extension.

## Installing an instance of Dwarf

If you haven't already, read the [[Getting Started]] instructions to set up an instance of Dwarf.

## Starting a new extension

If you haven't already, [[start a new Dwarf extension]].

## Adding extra metadata

### Version your extension

```__init__.py```

Dwarf supports [semantic versioning](https://semver.org/) of extensions. You can add version information to your extension by adding the following to your `__init__.py`:

```python
__version__ = '1.0.0'
```

### Add package requirements to your extension

```requirements.txt```

If your extension requires an external package that can be installed via pip, add the requirement to your requirements.txt. For instance:

```
numpy
git+https://github.com/matplotlib/matplotlib
```

## Externalise and expose the extension's logic

```controller.py```



## Adding commands, event listeners and background tasks

cog.py

### Add commands

### React upon an event signalled by Discord

### Run logic in the background

## Store data in the database

models.py

## Extend the web frontend

views.py

## Serialize the extension's data and logic

serializers.py

## Expose pages and serialized data to the web

urls.py

## Fine-tune API permissions

permissions.py
