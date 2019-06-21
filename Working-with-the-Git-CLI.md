This is a basic guide only meant to get you started with git. For in-depth resources, see [this](https://try.github.io/).

1. [Cloning the Repository](#cloning-the-repository)
2. [Adding Upstream Remote](#adding-upstream-remote)
3. [Creating a New Branch](#creating-a-new-branch)
4. [Staging Changes](#staging-changes)
4. [Discarding Changes](#discarding-changes)
5. [Committing Changes](#committing-changes)
6. [Pushing Commits](#pushing-commits)
7. [Pulling Changes](#pulling-changes)

### Cloning the Repository

Download your fork of the repository to your computer by cloning it. You should have already retrieved your fork's Git URL as described in _[[Creating a Fork]]_.

```bash
git clone https://github.com/yourname/seasonalbot
```

Once cloned, change your working directory to the repository:

```bash
cd seasonalbot
```

### Adding Upstream Remote

Adding a _remote_ to the main GitHub repository you forked off will allow you to later update your fork with changes from the main repository. 

Generally, a _remote_ designates a repository that is on GitHub rather than on your computer. `origin` will refer to your fork on GitHub. `upstream` will refer to the main repository on GitHub.

```bash
git remote add upstream https://github.com/python-discord/seasonalbot.git
```

If you use SSH, use `git@github.com:python-discord/seasonalbot.git` for the URL instead.

### Creating a New Branch

You will be committing your changes to a new branch rather than to `master`. This is done for the sake of organisation; the reasons for this become clearer once you start to work on multiple pull requests. You can name your branch whatever you want, but it's recommended to name it something succinct and relevant to the changes you will be making.

Run the following command to create a new branch. Replace `branch_name` with the name you wish to give your branch.

```bash
git checkout --no-track -b branch_name upstream/master
```

### Staging Changes

There are four different types of files in git:

* _staged_: these files have been modified and will be committed
* _unstaged_: these files were already present but have been modified
* _untracked_: these files are new to the repository
* _ignored_: specified in `.gitignore`, these files will never be committed, remaining only on your computer

As you can see, only staged files will end up being committed. You can get an overview of this using `git status`. If you wish to commit unstaged or untracked files, you need to add them with `git add` first:

```bash
# Add files individually
git add path/to/file.py path/to/other_file.py

# Add all unstaged and untracked files in a certain directory
git add path/to/folder

# Add all unstaged and untracked files
git add .

# Unstage a file
git reset -- path/to/file.py
```

### Discarding Changes

Be careful, these operations are irreversible!

```bash
# Discard changes to an unstaged file
git checkout -- path/to/file

# Discard ALL uncommitted changes
git reset --hard HEAD
```

### Committing Changes

The basic command for committing staged changes is `git commit`. All commits must have a message attached to them.

```bash
# Commit staged changes and open your default editor to write the commit message
git commit

# Specify the message directly
git commit -m "Turn pride avatar into an embed"

# Commit all staged and unstaged changes. This will NOT commit untracked files
git commit -a -m "Update d.py documentation link"
```

### Pushing Commits

Commits remain local (i.e. only on your computer) until they are pushed to the remote repository (i.e. GitHub). 

The first time you push on your new branch, you'll need to set the upstream when you push:

```bash
git push -u origin branch_name
```

Any subsequent pushes can be done with just `git push`.

### Pulling Changes

Sometimes you want to update your repository with changes from GitHub. This could be the case if you were working on the pull request on two different computers and one of them has an outdated local repository. You can pull the changes from GitHub with:

```bash
git pull
```

You can also pull changes from other branches such as from branch `master` in `upstream`:

```bash
git pull upstream master
```

This should generally only be needed if there are [merge conflicts](https://help.github.com/en/articles/about-merge-conflicts) that you need to resolve manually. Conflicts arise when you change the same code that someone else has changed and pushed since you last updated your local repository.