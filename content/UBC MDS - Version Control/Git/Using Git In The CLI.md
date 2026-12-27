We will be using Git in the **command-line interface**

First, we must open a integrated terminal in VS Code on our codespace:

- **1.)** We can open the terminal on any IDE using `CMD + SHIFT + P` and selecting `View: Toggle Terminal`

- **2.)** Verify that Git is installed by running the appropriate command

- **3.)** Show the Git help documentation to get a list of commands

![[Screenshot 2026-08-23 at 9.49.24 PM.png]]

Now, we need to **Set our Git identity** to **configure author details**

Setting our Git identity is important before we version our game as Git can properly associate us as the author for any changes we make

To set **display name**, type this command: 

```bash
git config --global user.name "First Last"
```

To set **email address**, type this command: 

```bash
git config --global user.email "email"
```

You can confirm the changes  by viewing all configs made: 

```bash
git config --global --list
```

```text
pager.log=false
core.pager=less -FX
core.hookspath=/home/vscode/.vscode-remote/data/Machine/exercise-monitor/.githooks
user.name=Abdullah Naeem
user.email=abdunaeem002@gmail.com
```

