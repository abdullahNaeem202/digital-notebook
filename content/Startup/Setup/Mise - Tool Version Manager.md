## What is Mise? 

Mise is a development environment setup tool useful for frontend developers. It is a **polyglot tool version manager** and can be used to manage and switch between different versions of programming languages you have installed (Python) on the same system easily. 

- Allows you to switch sets of environment variables in different project directories 

## Installation 

Mise can be installed with `brew` or `curl` on any terminal. 

```bash
brew install mise 
curl https://mise.run | sh
```
## Main Features and Functionality

- Install and manage dev tools like node, python...

- Manage different versions of these tools all in one terminal 

- Run Tools with specific versions

## Mise Exec and Run - Installation

You can use `mise exec` to download and install a tool if not already installed on your machine: 

```bash
mise exec python@3 -- python 
# this will download and install Python if it is not already installed 
# Python 3.13.2
```

- `@3` can be used to automatically install the newest version of `Python3`

Or to install node v24: 

```bash
mise exec node@24 -- node 
# this will download and install node v24... if it is not already installed 
```

> [!note] 
> Running these commands will NOT replace the global version of Python or Node that you have installed on your machine. Only in `mise` will the Python version be updated to `3.13.2` but if you have Python `3.10.2` installed locally on your machine, it will stay at `3.10.2`.

## Checking Mise Version vs Local Version On Terminal

Checking Python versions for example: 

```bash
python3 --version # base version

mise exec python@3 --python --version # mise Python version

```

## Mise Use and `mise.toml` - Installation and Activation

`mise use` will install tools if they are not already installed and activate the tool by appending it to the `mise.toml` file that is generated. A typical use case is as follows once a project directory is cloned: 

```bash
cd project_dir
mise use -p node@24 # I want to use node v24.. in this project
node --version  # v24.x.x
```

A local `mise.toml` file is generated, you will see the installed tool in this file as follows: 

```bash
[tools]
node = "24"
```

## What If I Want to Set a Tool to a Global Version?

Setting a tool to a global version will automatically enable that tools version across all projects on my system, not just on this one project. This is more of a general use case when it is needed. Similar to before, a `mise.toml` will be created with this version of `node`.

```bash
cd project_dir
mise use --global node@24
node --version
```

**Order of Preference When Running**: When I run `node`, `mise` will check:


1.) Local `mise.toml` file in the current project directory 

2.) Parent Directories

3.) Global config (the ``--global`` if we used it)

4.) System `node` version


