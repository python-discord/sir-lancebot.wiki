The PyCharm interface has a set of Git actions on the top right section of your workspace:

![](https://i.imgur.com/1LsyMx9.png)

In order from left to right these are:
- Update
- Commit
- History
- Revert

As we work on our project we are going to want to make commits. Commits are effectively a log of changes you made over time.

Before making any commits, you should make the branch for the PR you're about to work on. At the bottom of the PyCharm workspace, you'll see the current git branch, which you can click to show a menu of actions. You can click `New Branch` to create a new one, and name it something short that references what the PR is to accomplish. Before making new branches, be sure you change to `master` and ensure it's up to date before creating a new branch.

![](https://i.imgur.com/A9zV4lF.png)

After making changes to the project files, you can commit by clicking the `Commit` button that's part of the git actions available on the top right of your workspace.

The flow of making a commit is as follows:

1. Select the files you wish to commit.
2. Write a brief description of what your commit is.
3. See the actual changes you commit does, and optionally tick/untick specific changes to only commit the changes you want.
4. Click `Commit`.

![](https://i.imgur.com/MvGQKT9.png)

To create a new branch, 

TODO

Once you have made a few commits and are ready to push them to your fork repository, you can do any of the following:
- Use the VSC Menu `VSC` → `Git` → `Push`
- Use the VSC popup <kbd>ALT</kbd>+<kbd>\`</kbd> → `Push`
- Use the Push shortcut: <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>K</kbd>

You should see a window listing commits and changed files.  
Click `Push` when you're ready and it'll submit the commits to your forked repository.

### Further Reading

- [PyCharm Git Integration](https://www.jetbrains.com/help/pycharm/using-git-integration.html)
- [Git](https://try.github.io)