**Merge Conflict**: A merge conflicts happens when **changes are made to the same file on two different branches**

Consider this example where we have a `main` branch and a `my-resume` branch. 

**Whats Happening**: 

- **1.)** A repository is created in `main` and a `resume.md` file is added to the repo

- **2.)** After adding `resume.md`, a new branch called `my-resume` is created and an commit is made to update the skills section of our resume. 

- **3.**) At the same time, another developer also updates the skills area of my resume and adds the commit on the `main` branch. 

- **4.)** One developer continues to add other changes (unrelated) on the `my-resume` branch. 

- **5.) MERGE CONFLICT**: When we want to merge the changes in `my-resume` into `main`, we get a merge conflict. 

	- Since both branches have modified the `resume.md` file in some way.

So essentially, the conflict happened because `resume.md` was modified on both branches. 

![[Screenshot 2026-08-25 at 6.06.15 PM.png]]

### Opening a PR to Fix a Clear Merge Conflict 

In the exercise provided in this GitHub skills section, a scenario like the above has been provided. 

Lets say we want to merge the changes in `my-resume` into `main`. We can create a PR titled `Resolve a merge conflict` to fix the merge conflict that will be there. 

- When we try to merge, GitHub will say that we cannot because of the modifications made in `resume.md` in both branches. 

![[Screenshot 2026-08-25 at 6.15.39 PM.png]]

![[Screenshot 2026-08-25 at 6.16.49 PM.png]]