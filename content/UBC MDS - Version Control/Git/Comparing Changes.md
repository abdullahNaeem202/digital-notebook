**How can Git show us what was changed BEFORE we commit to the project history?**

We need to understand how file differences work 

### Understanding Diffs

Git uses symbols and colors to show **file changes**

- `+` in green indicates that lines **were added**

- `-` in red indicates that lines **were removed**

```text
+ This is a line that was added
- This is a line that was removed
```

### Important Commands

Use this command to show differences between development states:

```bash
git diff # shows differences betweeh the working directory and the staging area

git diff --staged # shows differences between the staging area and the PREVIOUS commit

git diff HEAD~1 # shows differences between the current commit and the previous commit
```

### View Differences in the CLI

We will make three changes to the game in `src/index.html` and view differences

- Modify the `Score` label to `Current Score`

- Add the `High Score` information

- Remove the `status` information

To view differences between our working directory and the last commit:

```bash
git diff src/index.html
```

The lines of code that were removed are in read

The lines of code that were added are in green

![[Screenshot 2026-08-23 at 11.35.53 PM.png]]

**NOTE**: Diffs are displayed here because the current working directory **DOES NOT** match the staging area (since we havent added)

We can now add these changes to the staging area

```bash
git add src/index.html
```

After adding, if we run the same comparison again, **no changes will be displayed** because the working directory is the same as the staging area

```bash
git diff src/index.html
```

We can also view the differences between **the staging area and the last commit**

```bash
git diff --staged src/index.html
```

![[Screenshot 2026-08-23 at 11.39.33 PM.png]]

Once added to the staging area, we can commit the changes with a message

```bash
git commit -m "Add element for showing high score"
```

### View Differences Using VS Code

We will now make some more changes to the game in `src/patterns.js` and use VS Code to show differences

Once we change the code, the VS Code file explorer will indicate that `src/patterns.js` has changed and will show an `M` beside it for modified

- We still havent committed the changes yet, we just made the change

![[Screenshot 2026-08-23 at 11.43.13 PM.png]]

In the Source control tab on VS Code, we can **double click the `src/patterns.js` file** to view diffs

- The red lines show what the code was previously 

- The green lines show the code that was added or modified

**If the comparison view is visible, then it means we havent moved the modified file to the staging area**

![[Screenshot 2026-08-23 at 11.44.35 PM.png]]

Once added, the diffs are **no longer visible** since the current file matches the staging area

![[Screenshot 2026-08-23 at 11.47.24 PM.png]]

We can now commit the changes with a message