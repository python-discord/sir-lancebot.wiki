
Please ensure you read the [contributing guidelines](https://github.com/python-discord/seasonalbot/blob/master/CONTRIBUTING.md) in full.

1. [Requirements](#requirements)
2. [Test Server & Bot](#test-server--bot)
3. [Fork the Project](#fork-the-project)
4. [Development Environment](#development-environment)
5. [Working with Git](#working-with-git)

### Requirements

-   [Python 3.7](https://www.python.org/downloads/)
-   [Pipenv](https://pipenv.readthedocs.io/en/latest/install/#installing-pipenv)
-   Git
    -   [Windows Installer](https://git-scm.com/download/win)
    -   [MacOS Installer](https://sourceforge.net/projects/git-osx-installer/files/) or `brew install git`

### Test Server & Bot

To test the your changes to the bot, you need to [[create your own test server|Creating a Test Server]] and then [[create a bot account|Creating a Bot Account]] to invite to the test server.

### Fork the Project

You will need to create your own copy of the repository. This is done by [[creating a fork]]. You will do all your work in your fork rather than directly in the main repository. Once you are ready, there will be a process to merge changes from your fork into the main repository. This is covered later in the [_Working with Git_](#working-with-git) section.

### Development Environment

Once you have your fork, you need to download it onto your computer. This is done by _cloning_ the repository. Once you have cloned it, you should proceed to install the project's dependencies.

Cloning and installing dependencies may be done differently depending on your code editor/IDE, so different guides have been written to explain those processes in detail. If you are new to this you may find it easier to use PyCharm. Refer to one of the following guides:

* [[PyCharm|Getting Started with PyCharm]]
* [[Visual Studio Code|Getting Started with Visual Studio Code (VSCode)]]
* [[Command Line|Getting Started with the Command Line]]

### Working with Git

Working with git can be intimidating at first, so feel free to ask for any help in the server.

The basic workflow is as follows:

1. Create a new branch
2. Commit some changes to that branch
3. Test your changes on your test server
4. Push the commits
5. [[Create a pull request|Pull Requests#creating-a-pull-request]]
6. Address any automated checks (the Azure DevOps builds) that fail on your pull request
7. Let people know your pull request is ready for [[reviews|Pull Requests#review-process]]
8. Address any requested changes left by reviewers
9. The pull request will be merged once it gets two approvals

For details, refer to one of the following guides:

* [[Working with Git in PyCharm]]
* [[Working with the Git CLI]]

#### Git Hooks with pre-commit

As described in the contributing guidelines, your changes must successfully pass linting checks before they can be merged. Every time you attempt to commit, pre-commit will run the linter. If the linter fails, your commit will be cancelled. Don't worry, your changes won't be lost; you'll just need to fix the linting errors and try to commit again. 

Run the following command in a terminal to install the pre-commit hooks:

```bash
pipenv run precommit
```
