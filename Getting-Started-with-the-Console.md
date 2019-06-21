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
git fetch --all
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

See _[[Configuring Environment Variables]]_.

### Running the Bot

```bash
pipenv run start
```