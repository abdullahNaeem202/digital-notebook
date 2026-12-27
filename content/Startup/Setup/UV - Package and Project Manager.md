## What are Python Virtual Environments in Development? 

Virtual environments are **independent Python environments** for each project you are working on so that no dependencies clash. You can setup a VE for a specific project when downloading dependencies and those dependencies will be inherent to that project. 

Essentially, these are *separate containers for each Python project*, each container includes: 

- Its own Python interpreter version 
	- The project gets its own `.venv/` folder

- Its own set of required and installed packages 
	- When working on this specific project, install packages into `./venv`

- Isolated from other projects and other virtual environments

### Main Advantages

- Manage project-specific dependencies without interfering with other projects on your computer. 

- Prevents version conflicts across different tools between projects (`Django 6` in project 1 breaks `Django 4` in project 2).

- Makes larger projects more reproducible and clean

### Virtual Environments Structure (`.venv/` folder)

When you activate and use a virtual environment for a specific project, the `.venv/` folder for that project contains its own **Python interpreter, packages, and relevant scripts**

- When you create a VE in `backend`, global Python on your system stays clean and the version of Python for your project stays in `backend`. 

Whenever you change something in the project (add a dependency into `uv.toml`, UV automatically syncs all changes with the `.venv/` folder so all newly added dependencies are synced with your project. .

## UV - Modern Python VE Package and Project Manager 

`uv` is a modern tool that replaces older and more slow package managers like `pip` or `pyenv` (about 100x faster than `pip`).

You can also use `uv` to install and manage different Python versions and run and install tools that are published as Python packages (`django...`).

### UV Installation

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
pip3 install uv #alt
uv --version
```

### Installing Tools with UV

You can install tools (Python included) that were not already installed previously on your machine using: `uv tool install`. 

> [!note] 
> This command is only used to install **global CLI tools** and should not be used to install specific `backend` dependencies. This is because we want all of our `backend` dependencies to be stored in our `backend` virtual environment. 


```bash
uv tool install ruff
ruff --version

uv python list #show all Python versions available for download and downloaded
uv python install 3.12  # installs python 3.12
uv python find 3.12 # shows the location of Python 3.12 on your machine
uv pip show djangoresetframework # shows the location and version of djangorestframework on your machine
```

## Run Python Scripts with UV: 

If I have written a Python program in a file `main.py`, I can run the code using: 

```bash
uv run main.py # runs main.py (using global Python version)

uv run --python 3.10 # runs main.py using Python 3.10 (if installed)
```

## Creating virtual environments with UV - `backend`

`backend` and `frontend` usually are responsible for different tasks and we switch between them when working on different focus points: 

| `backend` tasks                     | `frontend` tasks                     |
| :---------------------------------- | ------------------------------------ |
| Database modelling and data storage | App modification (screens and pages) |
| Authentication services and login   | Smooth navigation                    |
| Python and ML work                  | UI components                        |
|                                     | App styling                          |
|                                     | API calls from the app               |

> [!note]
> When working on the `frontend`, you dont need to create and activate a separate Python `venv` because Python is not being used in the `frontend` code. 

When downloading dependencies for a project in the `backend`, it is usually a good idea to create a virtual environment in `backend/`:

```bash
cd backend 
uv venv # creates a virtual environment in `backend/`
```

## Installing Dependencies Required for `backend`

**Once we have a VE for the `backend`**, we can install all the dependencies we need for the `backend` into this VE:

Example: `requirements.txt` lists the following packages and versions we need:  `asgiref == 3.11.1`, `django == 6.0.2`, `sqlparse == 0.5.5`. Install dependencies into the created `backend/.venv`:

```bash
uv pip install -r requirements.txt
```

## Activating the Virtual Environment in `backend`

Once all the dependencies in `requirements.txt` have been installed into the `backend` VE, we can activate the `backend`VE using the following commands: 

```bash
cd backend
source .venv/bin/activate # ACTIVATES THE BACKEND VE
python3 code.py runserver #runs the BACKEND server traditionally
deactivate #exit the backend VE
```

## Switching Between `frontend` and `backend`

**`backend`**: 

Switch into the `backend` environment when working with `Django` (running a server), installing any new Python dependencies, running any `backend` tests.

**NOTE**: You dont have to switch into the `backend` environment and activate it when running Python scripts, although you could if you want. `uv run` automatically points to the local `.venv`.

```bash
cd backend
uv run python3 code.py runserver # runs the BACKEND server using UV
```

**`frontend`**: 

There is no VE for the `frontend`, everything here and all the dependencies are controlled by `package.json`. Run the following to install any new dependencies into the `frontend`:

```bash
cd frontend 
npm install #using node
npm run dev # run the FRONTEND server
```








