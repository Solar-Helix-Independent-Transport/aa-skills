---
name: allianceauth-discordbot
description: How to extend allianceauth-discordbot (aadiscordbot, built on py-cord) from an AllianceAuth plugin app with extra Discord features, queries, and interactivity - not user linking, authentication, or role/nickname sync, which belong to AllianceAuth's Discord service (allianceauth.services.modules.discord) or discord-multiverse. Covers registering cogs via the discord_cogs_hook in auth_hooks.py, writing a cog module (commands.Cog subclass + module-level setup(bot)), slash commands and SlashCommandGroup with guild_ids from get_all_servers(), user/message context-menu commands with modals, @option autocompletes (including the ready-made search_characters/search_mains helpers), permission/auth checks with sender_has_perm/sender_has_any_perm/sender_is_authenticated, resolving the Auth user behind a Discord user with get_auth_user/get_discord_user_id, ephemeral replies and ctx.defer(), the 2000-character message limit with Paginator, sending channel messages and DMs from Celery tasks with aadiscordbot.tasks.send_message behind an apps.is_installed guard, attaching interactive ui.View buttons to a queued channel message via view_class, running async code inside the bot process with run_task_function, the async ORM in cogs, logging, packaging the bot as an optional extra, and unit-testing cogs with AsyncMock. Use this whenever building or modifying a Discord cog, slash command, or bot integration for an AllianceAuth app, or the user mentions aadiscordbot, AA-Discordbot, authbot, discord_cogs_hook, cogs, slash commands, SlashCommandGroup, py-cord, autocomplete, send_message, "DM the user", "post to a discord channel", "ping discord", or asks how to make their app talk to Discord - even if they don't name the bot explicitly.
---

`allianceauth-discordbot` (import `aadiscordbot`) is the shared Discord bot for AllianceAuth installations. It's one long-running process (`manage.py run_authbot`) built on **py-cord** (`py-cord>2,<3`, which owns the `discord` namespace). Apps never run their own bot. They do two things:

1. **Contribute cogs** (commands and interactivity) that the bot loads at startup, through a hook.
2. **Queue messages** from Django/Celery code with `aadiscordbot.tasks.send_message`. The bot consumes those messages from its own queue.

## What the bot is for

The bot adds **features on top of a Discord server that Auth already manages**: slash commands, queries against Auth data, interactive buttons, and notifications and DMs from apps. It doesn't own the Discord ↔ Auth relationship:

| Concern | Owner |
| --- | --- |
| Linking a Discord account to an Auth user, the `DiscordUser` record | AA's Discord service (`allianceauth.services.modules.discord`), or **discord-multiverse** for additional guilds |
| Membership and authentication | Auth (States/Groups), through those services |
| Role and nickname sync, removal on loss of access | The Discord service / discord-multiverse |
| Commands, queries, interactivity, messages from apps | **aadiscordbot** and your cogs |

A cog **reads** the link those services maintain (§3) and never writes it. When a feature needs a role change driven by membership, change the Auth group or state and let the service sync it.

## 1. Registering cogs

The bot calls every `discord_cogs_hook` at startup and runs `load_extension()` on each dotted module path the hook returns. Expose the list as a setting so site admins can disable individual cogs:

```python
# yourapp/app_settings.py
YOURAPP_DISCORD_BOT_COGS = getattr(settings, "YOURAPP_DISCORD_BOT_COGS", ["yourapp.cogs.widgets"])

# yourapp/auth_hooks.py
from allianceauth import hooks

from . import app_settings


@hooks.register("discord_cogs_hook")
def register_cogs() -> list[str]:
    return app_settings.YOURAPP_DISCORD_BOT_COGS
```

- Put cogs in `yourapp/cogs/<name>.py`, **one cog class per file**, each with a module-level `setup(bot)`.
- The hook is only called when the bot is installed. That's why cog modules may import `aadiscordbot` and `discord` at the top level, while the rest of your app guards those imports (§5).

## 2. Writing a cog

```python
# yourapp/cogs/widgets.py
from aadiscordbot.app_settings import get_all_servers
from aadiscordbot.cogs.utils.decorators import sender_has_perm
from discord import ApplicationContext, AutocompleteContext, Embed, option
from discord.commands import SlashCommandGroup
from discord.ext import commands

from allianceauth.services.hooks import get_extension_logger

from yourapp import __version__
from yourapp.models import Widget

logger = get_extension_logger(__name__)


async def search_widgets(ctx: AutocompleteContext) -> list[str]:
    return [
        name async for name in Widget.objects.filter(
            name__icontains=ctx.value
        ).values_list("name", flat=True)[:10]
    ]


class Widgets(commands.Cog):
    """
    Widget tools
    From yourapp
    """

    def __init__(self, bot) -> None:
        self.bot = bot

    widget_commands = SlashCommandGroup("widgets", "Widgets", guild_ids=get_all_servers())

    @widget_commands.command(name="about", description="About this app")
    async def about(self, ctx: ApplicationContext) -> None:
        embed = Embed(title="Widgets")
        embed.add_field(name="Version", value=__version__, inline=False)
        await ctx.respond(embed=embed)

    @widget_commands.command(name="lookup", description="Look up a widget")
    @option("name", description="Widget name", autocomplete=search_widgets)
    @sender_has_perm("yourapp.basic_access")
    async def lookup(self, ctx: ApplicationContext, name: str) -> None:
        widget = await Widget.objects.filter(name=name).afirst()
        if widget is None:
            return await ctx.respond(f"No widget called {name}", ephemeral=True)
        await ctx.respond(str(widget))


def setup(bot) -> None:
    bot.add_cog(Widgets(bot))
```

- **`guild_ids=get_all_servers()`** registers commands in every guild the site manages, including multiverse guilds. Set it once on the `SlashCommandGroup`; standalone commands use `@commands.slash_command(name=..., guild_ids=get_all_servers())`.
- **Options** are declared with the `@option(...)` decorator. Ready-made autocompletes live in `aadiscordbot.cogs.utils.autocompletes`: `search_characters`, `search_mains`, `search_corporations` and `search_corporations_on_characters`.
- **Context-menu commands** add right-click actions on a user or a message. Pair them with a modal to collect input:

  ```python
  @commands.user_command(name="Fine User", guild_ids=get_all_servers())
  @sender_has_perm("yourapp.add_fine")
  async def fine_user(self, ctx: ApplicationContext, user) -> None:
      await ctx.send_modal(FineModal(target_discord_id=user.id))
  ```

  `@commands.message_command(...)` works the same way, receiving `(self, ctx, message)`.
- **Replacing a built-in cog:** guard `setup` with `if bot.get_cog("Time") is None: bot.add_cog(...)`.

## 3. Identifying the caller and checking permissions

Resolve users through `aadiscordbot.utils.auth`. It checks whichever service manages the guild: the core Discord service or discord-multiverse.

```python
from aadiscordbot.cogs.utils.exceptions import NotAuthenticated
from aadiscordbot.utils.auth import get_auth_user, get_discord_user_id

user = get_auth_user(ctx.author, guild=ctx.guild)   # Discord user -> Auth User, raises NotAuthenticated
discord_id = get_discord_user_id(auth_user)          # Auth User -> Discord id, raises NotAuthenticated
```

Gate commands with the decorators in `aadiscordbot.cogs.utils.decorators`. When a check fails, the bot's error handler replies to the user:

```python
@sender_has_perm("yourapp.basic_access")
@sender_has_any_perm(["yourapp.a", "yourapp.b"])
@sender_has_all_perms(["yourapp.a", "yourapp.b"])
@sender_is_authenticated()      # linked to an Auth user
@sender_is_admin()              # bot admins (AuthBotConfiguration)
```

- Permissions are ordinary Django permissions on the Auth user (see `allianceauth-permissions`). Bot admins always pass.
- When a command's behaviour depends on a permission instead of being gated by it, wrap the check so it returns a boolean. The underlying `has_perm`/`has_any_perm` raise `commands.MissingPermissions` or `NotAuthenticated`:

```python
from aadiscordbot.cogs.utils.decorators import has_perm


def sender_can(ctx: ApplicationContext, perm: str) -> bool:
    try:
        return has_perm(ctx.user.id, perm, guild=ctx.guild)
    except (commands.MissingPermissions, NotAuthenticated):
        return False
```

## 4. Replying

- `ctx.respond(...)` answers the command, and `ctx.send(...)` posts follow-ups. Use `ephemeral=True` for anything personal.
- Discord expects a response within **~3 seconds**. Commands that query heavily should `await ctx.defer(ephemeral=True)` first.
- Messages are capped at **2000 characters**. Use embeds for structured output, and `Paginator` for long text:

```python
from discord.ext.commands import Paginator

pages = Paginator(prefix="", suffix="")   # default wraps each page in a code block
for line in lines:
    pages.add_line(line)
await ctx.respond(f"{len(lines)} results")
for page in pages.pages:
    await ctx.send(page)
```

## 5. Sending messages from your app

Keep the bot an optional integration: one guard in `app_settings.py`, and imports behind it.

```python
# yourapp/app_settings.py
from django.apps import apps


def discord_bot_active() -> bool:
    return apps.is_installed("aadiscordbot")


# yourapp/tasks.py
from yourapp.app_settings import discord_bot_active

if discord_bot_active():
    from aadiscordbot.tasks import send_message
    from discord import Embed


@shared_task
def notify_widget_ready(widget_pk: int) -> None:
    if not discord_bot_active():
        return
    widget = Widget.objects.select_related("owner").get(pk=widget_pk)
    embed = Embed(title="Widget ready", description=widget.name)
    send_message(channel_id=widget.channel_id, embed=embed)   # channel post
    send_message(user=widget.owner, embed=embed)              # DM to an Auth user
```

`send_message(message="", channel_id=None, user_id=None, user=None, user_pk=None, embed=None, countdown=0)` accepts any combination of targets.

- **DM Auth users with `user=` or `user_pk=`.** The bot resolves the Discord id (multiverse-aware) and skips users who have no linked account.
- To know in advance whether a DM can be delivered, for example to fall back to an Auth notification, call `get_discord_user_id(user)` and catch `NotAuthenticated`.
- When an action from a Django view would have sent Discord messages but the bot isn't installed, tell the user with `messages.warning(...)`.

How delivery works:

- `aadiscordbot.tasks.*` are routed to the `aadiscordbot` queue, and the bot process consumes it.
- Arguments must be JSON-serialisable; `send_message` converts embeds for you.
- Throughput is limited per task by `DISCORD_BOT_TASK_RATE_LIMITS`.

### Buttons and files on a channel message

```python
send_channel_message_by_discord_id.delay(
    channel_id, "Hostiles spotted",
    embed=embed.to_dict(),
    view_class="yourapp.cogs.views.ClaimView",   # dotted path; the bot instantiates it
    view_kwargs={"system": "Jita"},
    file=(csv_bytes, "report.csv"),
)
```

Queued views live in the bot's memory until their `timeout` or a bot restart, so use them for short-lived interactions.

### Running code inside the bot

To use the live bot object (guild state, fetching members):

```python
# yourapp/bot_tasks.py: the first argument is always the bot
async def post_guild_summary(bot, channel_id: int) -> None:
    channel = bot.get_channel(channel_id)
    await channel.send(f"Members: {len(channel.guild.members)}")


# from Django
from aadiscordbot.tasks import run_task_function

run_task_function.delay("yourapp.bot_tasks.post_guild_summary", [channel_id], {})
```

### Choosing a channel in the admin

To let admins pick channels from a list, add a foreign key to `aadiscordbot.models.Channels`. The bot keeps it in sync with Discord. That makes the bot a hard dependency (§7). Otherwise, store the channel id in a `BigIntegerField`.

## 6. Async ORM

Cog callbacks are coroutines, so use the async ORM there: `aget()`, `afirst()`, `aexists()`, `acount()`, and `async for` over querysets. Do slow work (ESI, bulk updates) in a Celery task, and reply or `send_message` when it's done.

## 7. Packaging and site setup

- **Optional integration:** declare `optional-dependencies.discordbot = ["allianceauth-discordbot>=X"]` and guard the imports (§5). Add the bot to the `test` extra and to `INSTALLED_APPS` in `testauth` so cog tests can import it.
- **Hard dependency** (bot models in migrations, or bot imports outside a guard): put `allianceauth-discordbot` in `dependencies`.
- Never depend on `discord.py`; it overwrites py-cord's `discord` namespace.
- **Site setup to document in your README:**
  - `"aadiscordbot"` in `INSTALLED_APPS`
  - `app.conf.task_routes = {"aadiscordbot.tasks.*": {"queue": "aadiscordbot"}}` in `celery.py`
  - the `aadiscordbot` logger in `LOGGING`
  - the `run_authbot` process
  - any new `YOURAPP_DISCORD_BOT_COGS` setting
- **Logging:** use your plugin's `get_extension_logger(__name__)` in its cogs. Inside the `allianceauth-discordbot` repo itself, use `logging.getLogger(__name__)` so messages reach the bot's own log handler.

## 8. Testing

```python
# yourapp/tests/test_cogs.py
from unittest.mock import ANY, AsyncMock, Mock, patch

from django.test import SimpleTestCase

from allianceauth.tests.auth_utils import AuthUtils
from allianceauth.utils.testing import NoSocketsTestCase

from yourapp.cogs.widgets import Widgets, setup
from yourapp.models import Widget
from yourapp.tasks import notify_widget_ready


class TestSetup(SimpleTestCase):
    def test_adds_cog(self) -> None:
        bot = Mock()
        setup(bot)
        bot.add_cog.assert_called_once()


class TestAbout(SimpleTestCase):
    async def test_responds_with_embed(self) -> None:
        ctx = Mock(respond=AsyncMock())
        await Widgets.about.callback(Widgets(Mock()), ctx)
        ctx.respond.assert_awaited_once()


class TestNotify(NoSocketsTestCase):
    @patch("yourapp.tasks.send_message", create=True)
    @patch("yourapp.tasks.discord_bot_active", return_value=True)
    def test_posts_to_channel(self, _active, send_message) -> None:
        widget = Widget.objects.create(name="w", channel_id=9876, owner=AuthUtils.create_user("owner"))
        notify_widget_ready(widget.pk)
        send_message.assert_any_call(channel_id=9876, embed=ANY)
```

- `create=True` lets the patch work whether or not the guarded import ran.
- Command objects keep the original coroutine on `.callback`.

## Gotchas worth knowing

- **Cogs that fail to import are skipped with a log entry**, and the bot keeps running. When a command is missing, check the bot log.
- **`guild_ids` is read when the cog loads.** Restart the bot after changing guild settings. Commands sync to Discord at startup.
- **Only queue through `.delay()`/`send_message`.** The `aadiscordbot.tasks.*` functions are queue stubs, and calling them directly raises.
- **Embeds go as dicts, views as dotted paths.** Everything on the queue must be JSON-serialisable.
- **Await every async ORM call.** An un-awaited `qs.aexists()` is a truthy coroutine.
