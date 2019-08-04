Create a text file named `.env` (*Note: The entire file name is literally `.env`*) in your project root:

Unix/Git Bash:
```bash
touch /path/to/project/.env
```

Windows Command Prompt:
```batch
type nul > path\to\project\.env
```

*The error `The system cannot find the file specified.` can be safely ignored.*

Open the file with any text editor and copy the following text into it:

```
SEASONALBOT_DEBUG=True
SEASONALBOT_TOKEN=0
SEASONALBOT_GUILD=0
SEASONALBOT_ADMIN_ROLE_ID=0
CHANNEL_ANNOUNCEMENTS=0
CHANNEL_DEVLOG=0
```

Set `SEASONALBOT_TOKEN` to the token you obtained in _[[Creating a Bot Account]]_. 

To retrieve IDs for your test server, first enable developer mode for your Discord client in `Settings` → `Appearance` → `Advanced`. From now on a `Copy ID` option will appear when you right click your server icon, channels, and roles (in `Server Settings` → `Roles`). Use this technique to retrieve the IDs and set the corresponding environment variables.

Note: These are only the basic environment variables. They will get the bot running, but certain features may not work unless some other environment variables are set (e.g. API tokens). See [`constants.py`](https://github.com/python-discord/seasonalbot/blob/master/bot/constants.py) for the rest of them; they'll be the constants that are using `environ.get`.

### Further Reading

- [Environment Variables (Youtube)](https://youtu.be/bEroNNzqlF4?t=27)