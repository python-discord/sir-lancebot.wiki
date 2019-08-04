Under Construction!

![](https://images.unsplash.com/photo-1495036019936-220b29b930ea?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=420&q=80)

***

If you haven't already done so, [[create a test server|Creating a Test Server]], [[create a test bot|Creating a Bot Account]], and [[fork the repository|Creating a Fork]].

1. [What is VSCode?](#what-is-vscode)
2. [Configuration](#configuration)
3. [Running the Bot](#running-the-bot)
4. [Helpful VSCode Extensions](#helpful-vscode-extensions)
5. [Further Reading](#further-reading)

# What Is VSCode?

Visual Studio Code (VSCode) is a lightweight but powerful source code editor which runs on your desktop and is available for Windows, macOS and Linux. It comes with built-in support for JavaScript, TypeScript and Node.js and has a rich ecosystem of extensions for other languages (such as C++, C#, Java, Python, PHP, Go) and runtimes (such as .NET and Unity).

VSCode is [open source](https://github.com/microsoft/vscode) and can be downloaded for free [here](https://code.visualstudio.com/)

# Configuration
## Python Extension
If you haven't already installed it, we highly recommend you install [Microsoft's Python Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python), which provides powerful tools to make writing Python code a breeze. The remainder of this tutorial assumes that this extension (and Python 3.7!) is installed.

## Debug Configuration
VSCode's Python Extension provides a built-in debugger for debugging your Python project, which supports local environment configurations. Check out Microsoft's [Python Debug Configurations in Visual Studio Code](https://code.visualstudio.com/docs/python/debugging) article for instructions on getting started with the debugger.

Here's a sample configuration framework for Seasonalbot:
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Seasonalbot",
            "type": "python",
            "request": "launch",
            "module": "bot",
            "env": {
                "PREFIX": "",
                "SEASONALBOT_TOKEN": "",
                "SEASONALBOT_DEBUG": "true",
                "SEASONALBOT_GUILD": "",
                "SEASON_OVERRIDE": "",
                "CHANNEL_ANNOUNCEMENTS": "",
                "CHANNEL_DEVLOG": "",
                "CHANNEL_SEASONALBOT_CHAT": "",
                "CHANNEL_SEASONALBOT_COMMANDS": "",
                "CHANNEL_SEASONALBOT_VOICE": "",
                "CHANNEL_SHOW_YOUR_PROJECTS": "",
                "AOC_JOIN_CODE": "",
                "AOC_ROLE_ID": "",
                "LOVEFEST_ROLE_ID": "",
                "SEASONALBOT_ADMIN_ROLE_ID": "",
                "OMDB_API_KEY": "",
                "TMDB_API_KEY": "",
                "YOUTUBE_API_KEY": "",
            }
        }
    ]
}
```

# Running the Bot

# Helpful VSCode Extensions

# Further Reading
* Microsoft's [Getting Started with Python in VS Code](https://code.visualstudio.com/docs/python/python-tutorial)