## What are Skills?

**Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks**

- Teaching Claude how to complete specific tasks in a repeatable way 

- Custom skills can be used to codify entire repeatable workflows (compliance checklist...)

- Use skills when we want Claude to follow the same steps every time we use it 

## Types of Skills

**Anthropic Skills**: These are skills created and maintained by Anthropic. 

- *Ex.)* Document creation capabilities for Excel, Word, PP, PDF files.

- Automatically invoked when relevant in the use case

**Custom Skills**: Skills you/organization create for specialized workflows and domain-specific tasks

- *Ex.)* Create a skill that structures meeting notes in a specific format or to execute the organizations data analysis workflows 

## Enabling Skills

- Make sure that "Code execution and file creation" is toggled as on 

- In settings, you can access the Skills section where you can toggle individual skills you have created as on or off. 

	- In settings, you can see any built-in skills by Anthropic and custom skills you have uploaded

## Using Skills in Practice 

**You dont need to manually activate a skill, Claude handles skill selection automatically based on the request**

- *Ex.)* Create an Excel spreadsheet tracking monthly expenses with formulas for totals

- *Ex.)* Generate a PDF report summarizing this data

NOTE: When Claude invokes a skill, you will see it mentioned in Claude's chain of thought as it is executing a prompt 

OUTPUT: A downloadable file you can save to your machine 

## File Execution 

**Claude is capable of working with you on slides, spreadsheets, and contract redline documents**

- You attach different documents and data spreadsheets into Claude, give it a prompt, and it helps you with your work 

- *Ex.)* Build a Q4 deck with two narrative angles and compare them 

- *Ex.)* Create a peer comps analysis from template 

- *Ex.)* Customize an NDA with another company with tracked changes

Claude can work with your **actual files** to create **updated versions of your files**

- You upload slides, contracts, or spreadsheets and Claude creates new slides, contracts, and adds edits

- NOTE: Give Claude access to external data sources by toggling "Allow limited network access" in an organizational setting

## Creating Custom Skills

**Custom Skills**: Lets you teach Claude your specific workflows, brand guidelines, and ways of working

## Creating A Skill Through Conversation

**1) Start a new chat** 

- Tell Claude what you want to create

- *Ex.)* I need a skill that applies our brand guidelines to presentations

**2.) Answer Claudes Questions**

- Claude will ask you questions relevant to the goal you want to achieve (What should this skill do? When might you use this skill?)

**3.) Upload Reference Materials**

- Templates, style guides, brand assets, examples of work..

**4.) Save Skill**

- When done, Claude creates a file containing your properly structured skill

## Skills vs Projects

**Projects store knowledge, skills perform tasks**

**Projects (Provide the Information)**:

- Hold the reference material that Claude needs to understand what you are doing 

- When context information is uploaded within a project, Claude will draw on that information for every conversation in that project 

**Skills (Process the information)**: 

- Encode how Claude should execute a task 

- Skills follow specific steps, methodologies, and any order of operations you want followed 

- Use skills when you have repeatable workflows you want Claude to run consistently 

![[Screenshot 2026-08-05 at 10.34.35 PM.png]]