First off, create a new Git repository for your extension. Once you have done that, clone it and create the following files in it:

`__init__.py` (for metadata)

`controller.py` (for exposing extension functionality)

`cog.py` (for adding bot commands, Discord event listeners and background tasks)

`requirements.txt` (optional, for defining package requirements of this extension)

`models.py` (optional, for adding data models)

`views.py` (optional, for adding web frontend views)

`serializers.py` (optional, for adding REST API endpoints)

`urls.py` (optional, for adding web frontend URLs)

`permissions.py` (optional, for fine-tuning REST API permissions)

**__init__.py**
```py
dependencies = []  # extensions this extension requires in order to work properly
```

**controller.py**  

`empty file`  

**cog.py**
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

Once you have done that, install the extension to your local Dwarf instance by invoking the `install <repository_url>` command (without <>). (The repository URL will be passed as is to the git executable installed on your system.) *(Hint: If your repository is private, you will have to switch to your SSH/command line session to enter your Git credentials there for security reasons.)*

Your extension was cloned to a package in the dwarf app that has the same name as the one you gave your extension when you installed it using the `install` command. Now you can add data models, commands, REST API URLs etc. If you like to learn by example, take a look at [this example extension](https://github.com/Dwarf-Community/Dwarf-Utilities). You can edit, stash, commit and push as usual, but you will have to restart Dwarf for changes to take effect. If you prefer to learn by following a step-by-step guide, **check out [this tutorial](https://github.com/Dwarf-Community/Dwarf/wiki/Tutorial:-Write-a-Dwarf-extension)**. 