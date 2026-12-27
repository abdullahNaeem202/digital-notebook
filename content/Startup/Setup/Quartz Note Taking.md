## What is Quartz?

Quartz is an tool for making the process of writing notes a lot easier with Obsidian 

- Can be used for personal notes - whether you want to keep it local or publicly host online

- Can publish Obsidian vaults as websites (link an Obsidian vault and write notes to make automatic changes)

- Can add wikilinks to link other parts of the vault from a specific page 

## Installation

This will create a folder called `quartz` on your system which you can then access using `cd`

```bash
git clone https://github.com/jackyzha0/quartz.git
cd quartz
npm i
npx quartz create
```

- Installs Quartz v4.5.2

## Quartz Folder Architecture 

Many files reside within the Quartz folder once it is installed 

### Content Subfolder

- One of the most important files in the Quartz folder is called ``content``

	- All of our obsidian notes are directly stored in this `content` subfolder

## Integrating Quartz with an Obsidian Vault - SymLink

Once you install Quartz, the `content` subfolder will be empty. First remove this empty subfolder and then point `content` to an Obsidian vault:

```bash
rm -rf content
ln -s "/PATH/TO/SPECIFIED/OBSIDIAN/VAULT" content # creates a hard link
```

**Key Advantages:**

- **Clean Structure**: Once set, Quartz will copy the folder structure that is on Obsidian so you can see all your notes laid out neatly on a local host. 
- **SymLink Updates**: As you write notes on Obsidian, notes automatically update on a local host 

Now Quartz is connected to the specified Obsidian vault.

## Index.m (Home Page)

``index.m`` is necessary for Quartz to properly work on a local host. You must manually add this markdown file to your vault directory on Obsidian 

- Used to add any summarization notes or main ideas about the documentation
- Can use this file and add **backlinks** that point to each section of my notes on Quartz

## Building Quartz Locally 

Once Quartz is initialized, you can build a local host using this command: 

```bash
npx quartz build --serve
```

This will start a local web server on your machine that will run Quartz on our computer. 

## Home Page Setup 

When the localhost is launched using the above command, the user will be redirected to a main home page that displays summary information. We can modify the contents of this home page through the following: 

```bash
cd content # from the quartz directory
zed index.md
```

### Making Changes and Pushing to GitHub

As I make changes locally on Quartz, these changes will not be updated automatically. I have to manually rebuild the server and push to GitHub. 

**1.) First, copy the updated `public` folder in Quartz to the GitHub Pages Repo: 

```bash
cp -r /path/to/your/quartz/public/* /path/to/your/<username>.github.io/
```

**2.) Commit and Push the Changes**: 

```bash
# change directory to the GitHub Pages Repo 
cd /path/to/your/<username>.github.io/
# git add the changes 
git add .
# commit all the changes you made, add a commit message
git commit -m "Update site"
# push the changes
git push
```


