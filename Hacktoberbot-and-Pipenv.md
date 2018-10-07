# Installing Hacktoberbot

## A Pipenv Primer
Rather than utilizing the traditional `requirements.txt` for installation, Hacktoberbot installation is handled by [Pipenv](https://pipenv.readthedocs.io/en/latest/), a tool designed to provide users and developers of applications with an easy method to setup a working environment.

It automatically creates and manages a `virtualenv` for your projects, as well as adds/removes packages from your `Pipfile` as you install/uninstall packages. It also generates the ever-important `Pipfile.lock`, which is used to produce deterministic builds.

Pipenv installation can be handled using `pip`:

    $ pip install --user pipenv

Note that this performs the Pipenv-recommended user installation to prevent breaking any system-wide packages. Detailed installation documentation is provided by the Pipenv project [here](https://pipenv.readthedocs.io/en/latest/install/#installing-pipenv).

The remainder of the Hacktoberbot's installation documentation assumes that Pipenv has been installed and the `pipenv` command is available to your shell.

## Installing Hacktoberbot

Start by cloning or downloading Hacktoberbot from Github. This wiki assumes that Hacktoberbot is installed to a `/hacktoberbot` directory.

`cd` into your project directory:

    $ cd hacktoberbot

The remainder of the commands in this wiki assume that you are in the project's base directory.

Next, install the Hacktoberbot environment from the project's `Pipfile`:

    $ pipenv install

This will create a virtual environment for the project and install all of the required modules.

Hacktoberbot can also be installed with its (optional) development-specific modules (e.g. `flake8`) by using the `--dev` flag.

## Running Hacktoberbot

Once Hacktoberbot has been installed using the project's `Pipfile`, it can be run using:

    $ pipenv run python bot.py

This runs the bot inside of the virtual environment created by Pipenv.

Additionally, you can activate a shell inside of the virtual environment using:

    $ pipenv shell

You will then be greeted by something similar to the following in your shell, indicating that the environment has been successfully activated:

    (hacktoberbot)$ 

Hacktoberbot can then be run using the usual Python command:

    (hacktoberbot)$ python bot.py

## Updating dependencies
See Pipenv's [Example Pipenv Workflow](https://pipenv.readthedocs.io/en/latest/basics/#example-pipenv-workflow) documentation for additional details

### Adding a module
Adding a new dependency to Hacktoberbot using Pipenv is as simple as:

    $ pipenv install <package>

This will install the package into Hacktober's virtual environment and automatically update the project's `Pipfile`.

As with `Requirements.txt`, Pipenv supports requiring specific versions of a module. For example:

    $ pipenv install aiohttp==3.3.2

See [PEP 440](https://www.python.org/dev/peps/pep-0440/#version-specifiers) for a detailed overview of version specifiers.

### Removing a module
Removing a dependency from Hacktoberbot using Pipenv is as simple as:

    $ pipenv uninstall <package>

This will uninstall the package from Hacktober's virtual environment and automatically update the project's `Pipfile`. `pipenv uninstall` also supports the `--all` and `--all-dev` flags, which allow the user to uninstall all packages or all development-specific packages, respectively.