If you haven't already done so, [[create a test server|Creating a Test Server]], [[create a test bot|Creating a Bot Account]], and [[fork the repository|Creating a Fork]].

1. [What is PyCharm?](#what-is-pycharm)
2. [Configuration](#cofngiuration)
    1. [Environment Variables](#environment-variables)
    2. [PyCharm Project Config](#pycharm-project-config)
3. [Running the Bot](#running-the-bot)
4. [Further Reading](#further-reading)

### What is PyCharm?  

PyCharm is a Python IDE (integrated development environment) that is used to make python development quicker and easier.  

Our instruction include PyCharm specific steps for those who have it, so you're welcome to give it a go if you haven't tried it before.

You can download PyCharm for free [here](https://www.jetbrains.com/pycharm/).

### Clone & Install Packages

Load up PyCharm and click `Check Out from Version Control` -> `Git`:

![](https://i.imgur.com/ND7Z5rN.png)

Test the URL with `Test` first and then click `Clone`.

![](https://i.imgur.com/gJkwHA0.png)

PyCharm will automatically detect the Pipfile in the project install the dependencies.

### Configuration

#### Environment Variables:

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

#### PyCharm Project Config:

Copy the contents of your `.env` file first.  
Click the `Add Configuration` button in the top right of the window.

![](https://i.imgur.com/Qj2RDwU.png)

In the Configuration Window do the following:

1. Click the plus on the top left and select `Python`.  
2. Add `bot` to the `Script path` input box.
5. Add `-m` to the `Interpreter options` input box.

![](https://i.imgur.com/3Cs05fg.png)

Click the folder icon for the `Environment variables` input box. In the new window, click the paste icon on the right side and click `OK`:

![](https://i.imgur.com/ET6gC3e.png)

Note: This should have your actual bot token and IDs as the values. If you copied the blank template from above and didn't update it, go back to do so first.

Click `OK` to save and close the Configuration window.

### Running the Bot

From now on, to run the bot you only need to click the `Run` button in the top right of PyCharm:

![](https://i.imgur.com/YmqnLqC.png)

### Further Reading

- [PyCharm](https://www.jetbrains.com/help/pycharm/quick-start-guide.html)
- [Environment Variables (youtube)](https://youtu.be/bEroNNzqlF4?t=27)
