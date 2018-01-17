This tutorial will guide you through every step of building a new Dwarf extension.

## Installing an instance of Dwarf

If you haven't already, read the [[Getting Started]] instructions to set up an instance of Dwarf.

## Starting a new extension

If you haven't already, [[start a new Dwarf extension]].

## Adding extra metadata

__init__.py, requirements.txt

## Externalise and expose the extension's logic

controller.py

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
