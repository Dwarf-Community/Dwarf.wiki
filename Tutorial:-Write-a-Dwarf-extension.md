This tutorial will guide you through every step of building a new Dwarf extension.

## Installing an instance of Dwarf

If you haven't already, read the [[Getting Started]] instructions to set up an instance of Dwarf.

## Starting a new extension

If you haven't already, [[start a new Dwarf extension]].

## Adding commands, event listeners and background tasks

```cog.py```

Dwarf uses the `discord.py` Discord API library to interface with Discord. As a result, commands and event listeners are to be placed inside so-called cogs, specifically, inside a class inside the cog module (the class is the actual cog). A cog is simply a class that holds the commands, event listeners and background tasks of an extension.

### Create new commands

To add a new command, define a coroutine function using `async def`, add a parameter called `ctx` (the Context of the command invokation), decorate the coroutine function with `commands.command()` and place it inside the class in your `cog` module. Example:

```python
    @commands.command()
    async def ping(self, ctx):
        """Calculates the ping time."""
        # [p]ping

        t_1 = time.perf_counter()
        await ctx.trigger_typing()  # tell Discord that the bot is "typing", which is a very simple request
        t_2 = time.perf_counter()
        time_delta = round((t2-t1)*1000)  # calculate the time needed to trigger typing
        await ctx.send("Pong.\nTime: {}ms".format(time_delta))  # send a message telling the user the calculated ping time
```

To provide the command you added with some functionality, check out [discord.py's documentation on creating commands](http://discordpy.readthedocs.io/en/rewrite/ext/commands/commands.html), the [documentation on the command decorator](http://discordpy.readthedocs.io/en/rewrite/ext/commands/api.html#command) and the [documentation on the Context object](http://discordpy.readthedocs.io/en/rewrite/ext/commands/api.html#context) (`ctx`). **Hint:** There is one difference when writing commands using pure discord.py compared to using Dwarf; with Dwarf, command groups are created implicitly as needed. All you need to do to group commands is to prefix the name of the command with the group name followed by an underscore. Groups are resolved recursively, so it is possible to create a command inside a group inside a group, and so on. Example:

```python
    @commands.command()
    async def group_subgroup_command(self, ctx):
```

This also means you can't use underscores in command names without Dwarf creating a command group. However, you can also create command groups manually to make them functional commands on their own:

```python
    @commands.group()
    async def play_game(self, ctx):
        await ctx.send("'game' subgroup of group 'play' invoked without subcommand")
        await self.bot.send_command_help(ctx)
```

### React upon an event being triggered

Any coroutine function defined in the cog class whose name starts with `on_` is recognized as an event listener. Example:

```python
    async def on_command_completion(self, ctx):
        await ctx.send("command {} was invoked successfully".format(ctx.command.name))
```

Every event can require its listeners to accept different arguments; check the [Event Reference Part 1](http://discordpy.readthedocs.io/en/rewrite/api.html#discord-api-events) and [Event Reference Part 2](http://discordpy.readthedocs.io/en/rewrite/ext/commands/api.html#event-reference) for further details on every event you can create listeners for.

### Run logic in the background

Any coroutine function defined in the cog class whose name starts with `do_` is recognized as a background task to be ran as soon as the bot is connected to Discord. Such a background task must take a state parameter (usually called `state`). The state is simply a `dict` in which the task can store its progress in, for instance. You don't have to use the state, but the task will start from scratch if it wasn't done executing when the connection to Discord gets interrupted or the bot is being restarted. Examples:

Creating a task that executes once on startup:

```python
    async def do_say_hello(self, state):
        step = state.setdefault('step', 1)
        if step == 1:
            print('Step 1')
            step = state['step'] = 2
        if step == 2:
            print('Step 2')
            step = state['step'] = 3
        if step == 3:
            print('Step 3')
        return
```

Creating a task that will execute continuously:

```python
    async def do_say_hello_every_minute(state):
        seconds_passed = state.setdefault('seconds_passed', 0)
        while True:
            if seconds_passed == 60:
                print("Hello World!")
                seconds_passed = state['seconds_passed'] = 0
            await asyncio.sleep(1)
            seconds_passed = state['seconds_passed'] += 1
```

## Store data in the database

```models.py```

## Externalise and expose the extension's logic

```controller.py```



## Extend the web frontend

```views.py```

## Serialize the extension's data and logic

```serializers.py```

## Expose pages and serialized data to the web

```urls.py```

## Fine-tune API permissions

```permissions.py```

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