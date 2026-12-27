### The Git Workflow

There are **three main areas** managed by the Git Workflow: 

- **1.) Working Directory**: This is the place for all your project files where changes are being made 

- **2.) Staging Area**: This is a preparation or a transition area used for grouping changes you want to save to history 

- **3.) Repository**: This is the place to store all permanent records of your projects development history 

![[Screenshot 2026-08-23 at 9.59.27 PM.png]]

### Important Git Commands

- `git init` - Start or initiate an new repository for versioning 

- `git add` - Group related changes together in the staging area, in preparation before you commit them

- `git commit` - Save or **commit changes** in the staging area to the projects history 

	- `git commit -m "message..."` to write a short description of the changes you made to keep everything organized

- `git status` - used to view the current status of your working directory and what it is in the staging area

- `git checkout` - change your working directory to a different version from the repos history

	- Can be used to switch to another branch that was created

### Initialize a Project Repository Using the CLI

**GOAL**: Add version control to the game and **commit the current version**

- **1.)** In the CLI, navigate to the project directory

Before anything can be changed, we must be in the directory of our project or repository 

```bash
cd /workspaces/stack-overflown
```

- **2.)** Initialize a new Git repository for the project

```bash
git init
```

Once a new Github repository is created, we will automatically switch to `main`

- **3.)** Check the status of the repository 

```bash
git status
```

![[Screenshot 2026-08-23 at 10.09.26 PM.png]]

- **4.)** Add the game files to the staging area to prepare for committing 

To add **all the files to staging**: 

```bash
git add src/*
```

Now when you check status, each file is identifies as a new file that is to be committed.

![[Screenshot 2026-08-23 at 10.11.51 PM.png]]

- **5.)** Commit the changes to the repos history

```bash
git commit -m "Initial commit"
```

![[Screenshot 2026-08-23 at 10.13.15 PM.png]]

Now checking status, we will see that our **working tree is clean**, meaning that our current copy perfectly matches the history.

### Working on a File and Committing Changes

**GOAL**: Add a `README.md` file to our project structure and commit the changes to our projects history. 

- **1.)** Create a new file in VS Code and call it `README.md`

- **2.)** Open the newly created file and add content to it.

You can also do the same thing we did above using VS Code:

- **3.)** In the left navigation, select `Source Control` tab and notice that the `README.md` file is listed under the **changes area**

- **4.)** Move the file to the staging area by hovering over the file and clicking `+`

- **5.)** Type a commit message and press `Commit`




