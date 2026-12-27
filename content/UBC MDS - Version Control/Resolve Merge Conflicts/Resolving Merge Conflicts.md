### 3 Options for Managing a Conflict

- **1.)** Accept the version from the base branch (`main`)

- **2.)** Accept the version from the compare branch (`my-resume`)

- **3.)** Manually combine the changes from both branches

### When Should Conflicts be Resolved?

Conflicts can be resolved **as soon as they are noticed**. 

**What happens when we resolve the conflict?**: It doesnt automatically merge the PR in GitHub. 

*Reverse Merge Commit*: 

- The **conflicts resolution** is stored as a **reverse merge commit**. 

- In our example, when we resolve the conflict, some changes from the base branch `main` will be merged into the compare branch `my-resume`.

- In a reverse merge commit, only the compare branch `my-resume` is updated. This means you can test the resolved changes before merging yourself. 

**When the conflict is resolved, a reverse merge commit is made to the `main` branch**. From here, more work can be done on the compare branch as normal until the merge is done successfully. 

![[Screenshot 2026-08-25 at 6.25.19 PM.png]]

### Resolving the Merge Conflict - GitHub Text Editor 

To resolve a merge conflict, we can navigate to the opened PR. 

Near the bottom of the PR, we will see a message saying that there are conflicts that must be resolved: 

![[Screenshot 2026-08-25 at 6.28.01 PM.png]]

When we press on `Resolve Conflicts` and click on `Edit on the web`, a special text editor will open on GitHub that we can use to handle merge conflicts: 

This panel shows us: 

- The title of the PR 

- The number of conflicts in red 

- The file (in this case `resume.md`) that has conflicts

- A highlighted section will appear that shows **both versions of the conflict (one change made in `main` and the other change made in `my-resume`). 

![[Screenshot 2026-08-25 at 6.30.10 PM.png]]

### Resolving the Merge Conflict 

**To resolve the conflict**:

Decide which version to keep (from `main` or `my-resume`).  Let's suppose we decide to keep the version from the compare branch. Then we are going to delete `"built internal tools"` on line 27.

Now it should look like this: 

```text
<<<<<<< my-resume # merge conflict marker
- Contributed to open source projects
=======
>>>>>>> main # merge conflict marker
```

We can now remove the two merge conflict markers and keep the content we want. 

Now we can click on `Mark as resolved` and choose `Commit merge` on the top right of the text editor. 

- The commit we made is a **reverse merge commit**. We can see the hash ID and other information about the commit on the open PR.

![[Screenshot 2026-08-25 at 6.38.50 PM.png]]
