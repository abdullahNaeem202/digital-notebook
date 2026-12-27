### Understanding Branches

**Branches**: Lightweight pointers (labels) to specific commits.

- With branches, you can work on a dependant version of the game **without influencing the original**

- This is vital for parallel feature development and collaboration

### Key Ideas

- **``main`` branch**: the trusted version working of the software, the first branch.

- **Feature branch**: A safe and isolated place to develop without affecting `main`

- **Merging**: A process of **combining changes from different branches**

### Different ways of Combining Branches

#### Fast-Forward Merge

Move the new commits from the child branch onto the parent branch 

- **Before Merge**: We have a `main` branch with commits `A` and `B`. We have a feature branch with commits `C` and `D`. 

	- We want to move those commits `C` and `D` to our `main` branch

- **After Merge**: All the commits are now in one chain in `main`. Our feature branch commits have been integrated with `main` successfully.

![[Screenshot 2026-08-23 at 11.59.01 PM.png]]

#### Merge Commit

Apply the changes (in the feature branch) as a **single new commit on the parent branch**. We usually leave the child branch (feature branch) in the network. 

- **Before Merge**: We have a `main` branch with commits `A` and `B`. We have a feature branch with commits `C` and `D`. 

	- We want to move those commits `C` and `D` to our `main` branch

- **After Merge Commit**: We add a new commit `E` to our `main` branch which applies the changes in commits `C` and `D` of our feature branch. 

![[Screenshot 2026-08-24 at 12.01.41 AM.png]]

#### Squash Merge

Collapse the commits from the feature branch into a **single new commit on our parent branch**

- **Before Merge**: We have a `main` branch with commits `A` and `B`. We have a feature branch with commits `C` and `D`. 

	- We want to move those commits `C` and `D` to our `main` branch

- **After Squash Merge**: We add a new commit `C+D` to our `main` branch which combines the changes in commits `C` and `D` of our feature branch. 

![[Screenshot 2026-08-24 at 12.03.42 AM.png]]

### Important Git Commands

```bash
git branch my-new-feature #starts a branch from the current branch

git checkout my-new-feature #change your working directory to a different version (in this case the new feature)

git merge # apply the commits from one branch onto another branch
```

**The default merge is the FF Merge**

### Committing to a Branch (Using the CLI)

First, we can see what our Git history looks like, it should be perfectly linear as we dont have any branches other than `main` right now

```bash
git log --all --graph --oneline # show complete git history
```

![[Screenshot 2026-08-24 at 12.08.11 AM.png]]

Now, create a new branch and switch to it

```bash
git branch fix-incomplete-high-score # fix-incomplete-high-score is our new branch
git checkout fix-incomplete-high-score # switches to that branch
```

To verify we are in the branch `fix-incomplete-high-score`, we can use this command:

- The `*` indicates what branch we are currently on.

```bash
git branch --list
```

![[Screenshot 2026-08-24 at 12.09.41 AM.png]]

Once on the branch we want to be in, we can modify our code related to that feature or focus. In this case, we will modify `index.js` to fix the high score feature

Lets add and commit one change through the CLI: 

```bash
git add src/index.js
git commit -m "Add new variable for tracking high score"
```

Lets add and commit another change through the CLI: 

```bash
git add src/index.js
git commit -m "Add loading of stored high score"
```

Lets add and commit another change through the CLI: 

```bash
git add src/index.js
git commit -m "Add logic to keep track of highest score"
```

**Once all changes we want to make are added and committed**, we can view our history graph: 

- Our feature branch (`fix-incomplete-high-score`) has **3 more commits** than `main`, and our feature branch is marked with `HEAD` which clarifies what version we are on. 

- The commits above `main` are the commits on our feature branch 

![[Screenshot 2026-08-24 at 12.15.00 AM.png]]

### Merging the New Feature

Once the changes are committed on our feature branch, we can merge to our `main`

```bash
git checkout main # first switch back to main
git merge --no-ff fix-incomplete-high-score -m "Fix high score tracker"
```

- ``--no-ff``: using the "not fast forward" merge instead of the default to make the visual graph more interesting to look at. 

- We specify the branch we want to merge to main and a message

![[Screenshot 2026-08-24 at 12.17.53 AM.png]]

Once merged, we can look at our history graph (a graph view is better since we are dealing with branches):

```bash
git log --all --graph --oneline
```

- Notice all the linear commits until we made the new feature where we added 3 commits. (those 3 commits branch out of the linear pattern)

- The final merge was done (green line at the end) to merge our feature commits back to `main`.

![[Screenshot 2026-08-24 at 12.18.47 AM.png]]

Once the feature branch is successfully merged, we can safely remove the label to the feature branch (this does not delete the branch content)

```bash
git branch --delete fix-incomplete-high-score
```

### Commit to a Branch using VS Code

We can do the same thing we did above with VS Code.

- **1.)** In the left navigation bar, open **Source Control**. We can view how the graph panel update as we apply changes. 

- **2.)** In the bottom left corner, we can click on the branch name `main`. This will prompt for a menu to show up with all the available branches we have and options to create new ones. 

![[Screenshot 2026-08-24 at 12.25.50 AM.png]]

- **3.)** Create a new branch called `add-level-counter`

- **4.)** Now in `index.html` and `index.js`, add code and commit the changes. We are adding and committing changes to `add-level-counter`

After we commit all the changes in our branch, we should see the new commits in our git history 

**The graph panel now shows the entire history including the new commits we made on `add-level-counter`, the previous branch commits, and the original commits**

![[Screenshot 2026-08-24 at 12.32.54 AM.png]]

We still havent **merged the changes in `add-level-counter` to `main` yet**

- **5.)** Switch back to `main` first before merging

- **6.)** Go to source control, click on the three dots in Changes, then `Branch` and select `Merge`. This performs a default **FF Merge**

- **7.)** After the merge is complete, we usually delete the old branch and we can do that by going to source control, clicking on the three dots in Changes, then `Branch`, then select `Delete Branch`.

