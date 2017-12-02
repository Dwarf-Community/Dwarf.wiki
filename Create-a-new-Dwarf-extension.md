First off, create a new Git repository for your extension. Once you have done that, clone it and create the following files in it:

`__init__.py` (for metadata)

`api.py` (for exposing extension functionality)

`commands.py` (for adding bot commands)

`models.py` (optional, for adding data models)

`serializers.py` (optional, for adding REST API endpoints)

**__init__.py**
```py
dependencies = []  # extensions this extension requires in order to work properly
requirements = []  # PyPI packages this extension requires in order to work properly
```

**api.py**

`empty file`

**commands.py**
```py
import discord
from discord.ext import commands

from dwarf import permissions
from dwarf.bot import subcommand, send_command_help
import aiohttp


class ExtensionNameHere:
    def __init__(self, bot):
        self.bot = bot
        self.session = aiohttp.ClientSession(loop=self.bot.loop)

def setup(bot):
    bot.add_cog(ExtensionNameHere(bot))
```

**models.py**
```py
from django.db import models
```

**serializers.py**
```py
from rest_framework import serializers
```

Stash all these files, commit (e.g. “Initial commit”) and push.

Once you have done that, install the extension to your local Dwarf instance by invoking the `install <repository_url>` command (without <>). *(Hint: If your repository is private, you will have to switch to your SSH/command line session to enter your Git credentials there for security reasons.)*

Now you can add data models, commands and REST API endpoints (see [this example extension](https://github.com/Dwarf-Community/Dwarf-Utilities) for details on how to do this). Your extension was cloned to a package in the dwarf app that has the same name as the one you gave your extension when you installed it using the `install` command. You can edit, stash, commit and push as usual, but you will have to restart Dwarf for changes to take effect.