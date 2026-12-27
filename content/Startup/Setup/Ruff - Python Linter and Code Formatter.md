## Purpose 

Ruff is a tool that is designed to improve code quality in Python. It is a very fast and versatile Linter similar to `uv` as it is written in Rust. 

Linting is generally a very important tool when creating large source code files as it is used to analyze code to catch bugs, syntax errors, and style issues **without having to execute the program**. 

## Installation 

```bash
uv tool install ruff 
ruff --version
```

## Checking for Errors in a File

We can check for errors in a file by using the following command: 

```bash
ruff check file_name.py
```

- This command will parse through `file_name.py` and output a result that shows you how many errors the file has and which are fixable with ``--fix``

- The format of the output shown will be show the file name, the line number the error is on, and a error code relevant for that specific error with a message showing whats wrong: (the exact code causing the error is also shown)

- `E117` is a **Ruff error code**. The official Ruff documentation online goes through relevant error codes and explains them in more detail. On the documentation for error codes, it also shows you the exact way of how to fix the errors. [https://docs.astral.sh/ruff/rules/over-indented/]

- The output will only show errors that are not fixable automatically. 

```bash
E117 Over-indented (comment) # Over-Identied is the issue
   --> models.py:107:1 # this shows the file name and line number
    |
105 | # TaskQuerySet Class
106 | class TaskQuerySet(models.QuerySet):
107 |      # filters tasks that belong to a specific user
    | ^^^^^
108 |     def task_for_user(self, user: User) -> "TaskQuerySet":
109 |         return self.filter(user=user)
    |
```

>[!note]
>It is always a good idea to run `ruff check` after a file has been created and code has been written in order to see errors and then check the documentation to see how to fix the errors that do not get covered with ``--fix``

## Configuring Ruff - `pyproject.toml`

Ruff has so much more versatility and usability in general. To make as much use of this versatility, you can create a local Ruff configuration file in your project under `pyproject.toml`. 

- For example, you can automatically have `ruff check` fix errors without you having to use the flag ``fix``. 

- For example, you can extend the base rules of Ruff using `extend-select = `, under a seperate header. This might prompt new Ruff errors to pop up for the specified file when ``ruff check`` is run. 

	- Lint extension rules (with codes) can be found at: [https://docs.astral.sh/ruff/rules/]

	- It might be helpful to browse the rules section on the documentation and find rules with descriptions that match your coding style as they might be useful to add as extensions. 

**In `pyproject.toml`**: 

```toml
[tool.ruff] # for **general ruff settings** 
line-length = 100 # maximum line length to check for
target-version = "py311" # python 3.11
fix = true # when set to true, fixing is automatic when ruff check is run
respect-gitignore = true
src = ["src", "backend"] # target the backend
```

**Using ``[tool.ruff.lint]`` as a Separate Header**: 

- `select`: Replaces the default rule set of Ruff to only the listed rule sets. Learn more about the rule sets that are specified below here:  [https://docs.astral.sh/ruff/rules/]

- `extend-select`: Adds to the default rule set of Ruff based on the listed rule sets. 

- `ignore`: You can also configure Ruff to ignore certain rule sets/error codes. 

```toml
[tool.ruff.lint] # for **more specific lint settings**
select = ["E", "F", "I", "B", "UP", "SIM"] # select these rulesets 
extend-select = ["DJ"] # add this ruleset
ignore = ["E501"] # ignore this rule (error code)
preview = true
```

## Formatting Files 

You can also format your Python files using ``ruff format`` 

- This automatically formats ``file_name.py`` by ensuring that the code follows basic convention rules and regulations. 

- This will fix any indentation errors that you get with the code `E117`

```bash
ruff format file_name.py
```

>[!note]
>Generally run `ruff check` first to fix any linting issues and then run `ruff format` to do formatting. The order is important

## Activating the Watcher - Finding Errors as you Code 

Ruff can also be used to locate errors as code is being written in a file. To activate the watcher, run the following command: 

```bash
ruff check --watch file_name.py
```

The above command was run on my `models.py` file after all formatting and issues were resolved using ruff. The output on the terminal is shown below 

```bash
# [22:51:35 PM] Starting linter in watch mode...

# [22:51:35 PM] Found 0 errors. Watching for file changes.
```

Using this tool, Ruff will watch for any changes you make in the file and if an error is found in real time after saving, **the corresponding Ruff error code and message will pop up in the terminal**. 

