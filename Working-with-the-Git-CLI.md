### Cloning the Repository

Download your fork of the repository to your computer by cloning it. You should have already retrieved your fork's Git URL as described in the _[[Creating a Fork]]_ page.

```bash
git clone https://github.com/yourname/seasonalbot
```

Once cloned, change your working directory to the repository:

```bash
cd seasonalbot
```

### Adding Upstream Remote

Adding a _remote_ to the main GitHub repository you forked off will allow you to later update your fork with changes from the main repository.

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
TODO