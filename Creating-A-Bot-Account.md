Go to the [Discord Developers Portal](https://discordapp.com/developers/applications/) and click the `New Application` button, enter the new bot name and click `Create`:

![](https://i.imgur.com/q5wlDPs.png)

In your new application, go to the `Bot` tab, click `Add Bot` and confirm `Yes, do it!`:

![](https://i.imgur.com/PxlscgF.png)

Change your bot's `Public Bot` setting off so only you can invite it, save, and then get your token with the `Copy` button:

![](https://i.imgur.com/EM3NIiB.png)

Save your token somewhere safe so we can put it in the project settings later.

In the `General Information` tab, grab the Client ID:

![](https://i.imgur.com/pG7Ix3n.png)

Add the Client ID to the following invite url and visit it in your browser to invite the bot to your new test server:
```
https://discordapp.com/api/oauth2/authorize?client_id=CLIENT_ID_HERE&permissions=8&scope=bot
```

Optionally, you can generate your own invite url in the `OAuth` tab, after selecting `bot` as the Scope.