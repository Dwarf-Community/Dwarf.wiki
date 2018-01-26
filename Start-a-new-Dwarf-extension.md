First off, create a new Git repository for your extension. Once you have done that, clone it and create the following files in it:

`__init__.py` (for metadata)

`controllers.py` (for exposing extension functionality)

`cogs.py` (for adding bot commands, Discord event listeners and background tasks)

**Optional:**

`requirements.txt` (for defining package requirements of this extension)

`models.py` (for adding data models)

`views.py` (for adding web frontend views)

`serializers.py` (for adding REST API endpoints)

`urls.py` (for adding web frontend URLs)

`permissions.py` (for fine-tuning REST API permissions)

**\_\_init\_\_.py**

```py
dependencies = ()  # extensions this extension requires in order to work properly
incompatibles = ()  # extensions this extension is not compatible with
``` 

**cogs.py**

```py
import discord
from discord.ext import commands

from dwarf import Cog


class ExtensionNameHere(Cog):
    def __init__(self, bot, *args, **kwargs):
        super().__init__(bot, *args, **kwargs)
```

Stash all these files, commit (e.g. “Initial commit”) and push.

Once you have done that, install the extension to your local Dwarf instance by invoking the `install <repository_url>` command (without <>). (The repository URL will be passed as is to the git executable installed on your system.) *(Hint: If your repository is private, you will have to switch to your SSH/command line session to enter your Git credentials there for security reasons.)*

Your extension was cloned to a package in the dwarf app that has the same name as the one you gave your extension when you installed it using the `install` command. Now you can add data models, commands, REST API URLs etc. If you like to learn by example, take a look at [this example extension](https://github.com/Dwarf-Community/Dwarf-Utilities). You can edit, stash, commit and push as usual, but you will have to restart Dwarf for changes to take effect. If you prefer to learn by following a step-by-step guide, **check out [these instructions](https://github.com/Dwarf-Community/Dwarf/wiki/Write-a-Dwarf-extension)**.