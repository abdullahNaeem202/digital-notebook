### Understanding Git History 

**Git maintains a complete history of our entire project through commits**.

Each commit has: 

- **Unique Hash ID**: A unique identifier for a commit to reference it in the history 

- **Parent commit**: A reference to the **previous commit**, this creates a chain of commits

- **Author information**: Who made the changes

- **Timestamp**: When the changes were applied

- **Commit Message**: A description of the changes included in the commit

The `HEAD` pointer is an indicator of your **current position in the project history**. For our game and project history, the chain of commits with `HEAD` looks like: 

- We first made an initial commit to track our game files

- We then made a new commit and created a README file for game documentation

- We made one final commit and added to our README file for developer docs.

![[Screenshot 2026-08-23 at 11.10.07 PM.png]]

### Important Git Commands

Use this command to display a **detailed history of the project (commits made)**

```bash
git log
```

![[Screenshot 2026-08-23 at 11.14.57 PM.png]]

Other `git log` commands:

```bash
git log --oneline # shows one commit per line, less detail
git log --graph # shows a visual diagram, useful for diverging paths
```

![[Screenshot 2026-08-23 at 11.15.57 PM.png]]

### Preview a Past Commit and Return to the Latest Commit

Use this command to move to a **different point in the history**

```bash
git checkout
```

You can use `git checkout` to  access a specific commit 

- Essentially, you are checking out an **earlier version of the game** if you paste the commit id of the initial commit. 

```bash
git checkout <commit id> # 7686ad7
```

When you checkout to an earlier version of the game (in this case when the initial commit was made), **any changes you made after will not be visible in your working directory**

- in a **detached `HEAD` state**

- If we checkout to the initial commit, the `README.md` will no longer be visible

```bash
git checkout main
```

running the above command will reinstantiate `HEAD` so it points to `main`, making the `README` file visible again. 

![[Screenshot 2026-08-23 at 11.21.38 PM.png]]

### Exploring Git History Using VS Code

We can do the same thing we did above with VS Code directly. 

- **1.)** Open the **Source control tab** on VS Code

- **2.)** Right click on `Changes` and enable the `Graph` option 

	- The `Graph` panel has a timeline of your commit history in a graph format

	- Goes from bottom to top

	- You can also click on each element of the graph to see in more detail which files were committed in that specific commit

![[Screenshot 2026-08-23 at 11.23.43 PM.png]]


