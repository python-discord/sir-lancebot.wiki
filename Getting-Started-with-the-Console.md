1. [Repository Set Up](#repository-set-up)
2. [Installing Dependencies](#installing-dependencies)
3. [Configuration](#configuration)
4. [Running the Bot](#running-the-bot)

### Repository Set Up

See sections 1-3 in _[[Working with the Git CLI]]_ for details. The following is a summary of the commands needed:

```bash
git clone https://github.com/yourname/seasonalbot
cd seasonalbot

git remote add upstream https://github.com/python-discord/seasonalbot.git

# Replace branch_name with the desired name
git checkout --no-track -b branch_name upstream/master
```

### Installing Dependencies

This project uses Pipenv to manage dependencies. To install them, use

```bash
pipenv sync --dev
```

After that, set up the [[pre-commit hooks|Home#git-hooks-with-pre-commit]] to ensure your pushed commits will never fail linting:

```bash
pipenv run precommit
```

### Configuration

Create a `.env` file in your project root and copy the following text into it:

```
SEASONALBOT_DEBUG=True
SEASONALBOT_TOKEN=0
SEASONALBOT_GUILD=0
SEASONALBOT_ADMIN_ROLE_ID=0
CHANNEL_ANNOUNCEMENTS=0
CHANNEL_DEVLOG=0
```

Set `SEASONALBOT_TOKEN` to the token you obtained in _[[Creating a Bot Account]]_. 

To retrieve IDs for your test server, first enable developer mode for your Discord client in `Settings → Appearance → Advanced`. From now on a `Copy ID` option will appear when you right click your server icon, channels, and roles (in `Server Settings → Roles`). Use this technique to retrieve the IDs and set the corresponding environment variables.

Note: These are only the basic environment variables. They will get the bot running, but certain features may not work unless some other environment variables are set (e.g. API tokens). See [`constants.py`](https://github.com/python-discord/seasonalbot/blob/master/bot/constants.py) for the rest of them; they'll be the constants that are using `environ.get`.

### Running the Bot

```bash
pipenv run start
```