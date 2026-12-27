## February 23rd - Meeting 1

In todays meeting, me and Hamza hopped on call to brainstorm and start generating ideas for our app. 

### Tasks Completed 

- We finalized our main idea 

- We looked into some features we might want to implement for the MVP

- We looked into features we will implement in the future

- Developed a Dev Timeline 

	- MVP development will last for the first 3 months (until May 2026)

- Listed out each of our experiences with different programming languages

- Finalized tech stack

	- `frontend`: React Native in TypeScript 

	- `backend`: Django in Python

## February 24th - Meeting 2

In todays meeting, me and Hamza hopped on call to refine ideas for the app and do more ideation. We finalized the focus to our main selling point. We also fixed a few details related to the development timeline and what we want to accomplish for the MVP. 

Hamza helped me setup by installing all the relevant tools and setting up virtual environments. We now have boilerplate code for the `backend` and `frontend` and a GitHub repository. 

**The main problem we are solving**: prediction and behavioural based AI muslim assistant. 

### Tasks Completed

- Setup on my machine complete (all dependencies installed and VE)

- Refined the development timeline and MVP goals

- Boilerplate code and GitHub repository setup 

## February 27th - Meeting 3

In todays meeting, me and Hamza hopped on call and talked about our updates. Hamza said he was ready to start working on the AI planner skeleton and basic task CRUD. I am still in the process of familiarizing myself with basic web development and frameworks. 

Hamza helped me understand basic concepts in Django in this meeting. He also highlighted the AI feature on ZED and mentioned he uses the GitHub Copilot pro membership to help him code. 

### Tasks Completed

- Design doc clarification for Namaz Integration

- Discussion of core frameworks (Django)

## March 2nd - Meeting 4

In todays meeting, me and Hamza hopped on a call and talked about our updates. Hamza said he worked on writing more notes about Django and React Native. He also started working on **V1 of  the CRUD Planner Design Docs** which I helped him fill out. Hamza mentioned that in order to integrate Canvas with the AI planner, we will need to ask SFU for permission, I will look into that further. 

Today, I also managed to get Github Education which includes numerous offers free for students. Within this, is **GitHub Copilot pro for free**.

### Tasks Completed

- Starting working on design doc V1 for CRUD Planner

- More discussion of core frameworks 

- Focused on Backend discussion today. 

## March 7th - Meeting 5 

In todays meeting, me and Hamza hopped on a call and talked about our updates. Before this meeting, I added a couple of notes and ideas to V1 of the CRUD Planner Design Docs which we started last time. The following are the additions I made: 

- Added wake up time to a users sleep schedule 

- Added **User** as a foreign key to the User table and **Category** as a foreign key to the category table within the **Tasks** model. 

- Noted user timezone conversion (we will convert to the local time on the users frontend)

- Finalized Namaz API we will be using: [https://aladhan.com/prayer-times-api]

Hamza noted a few things as well on the design document: 

- Django libraries for testing backend and frontend functionality 

	- `Djangorestframework`: Enterprise level REST API 

	- `Django-cors-headers`: Creating a CORS config for the backend 

	- `Drf-spectacular`: Generate OpenAPI docs for API endpoints 

	- `Django-filter`: Used to filter or search for API endpoints

 Refer to [[Django Testing]] for more details

- A few more API endpoints for the backend related to user authentication and notifications 

### Tasks Completed

- Finalized mode for app delivery - IOS/Android 

- Finished off API endpoints for the `backend` and `frontend` and what libraries we will be using to test 

- Finalized prayer time API and time zone conversions to fit the users location

## March 11 - Meeting 6

In todays meeting, me and Hamza hopped on a call to discuss updates and plan tasks. Before this meeting, I continued to learn Django and familiarize myself with its many functions and tools. We also set up GIT branches where we will each be doing our own tasks. 

I am responsible for creating the `Task` application and `categories` models. I will also be testing the models I create in `models.py` and all the API endpoints in `views.py` for the two models. 

Hamza helped me setup by reviewing how to create **GitHub branches** and push code seamlessly and independently so there are no problems in the `main` branch. In this way, both of us are able to work on our own tasks and there is a smaller chance of merge conflicts happening. 

```bash
git branch <branch_name> # creates a new branch called branch_name
git checkout branch_name # switches your wd to the branch that was created
```

**If you want to create a branch AND switch to it in one line**: 

- For example, the command below will create the new branch and switch to it automatically, `main` is the parent that we are creating this branch from 

- Once we created our branch **locally**, we must send it to GitHub by pushing the branch and putting our work on the repo. 

```bash
git checkout -b abdullah/tasks main
git push -u origin abdullah/tasks
```

**If you want to pull changes from an Merged Pull Request**: 

Your co-worker just pushed changes from his branch (`users`) into `main`. You now want to access his changes on your machine. In other words, your co-worker succesfully merged his Pull Request into the `main` branch. 

**Merging**: If we are currently in our branch `tasks`, we need to pull  the changes from `main:` 

```bash
git pull origin main 
```

**In The Case of a Merge Conflict**: To fix divergent branches, we need to specify how to reconcile them. To do this, run the following command to merge without rebasing and then pull again: 

```bash
git config pull.rebase false 
git pull origin main 

# alternative 
git pull origin main --no-rebasde
```

>[!note] 
>Once in a branch, edit and modify code specific to tasks within that branch and make sure to stage and push any commits while being in your branches working directory

### Tasks Completed 

- Assigned individual tasks for each of us to complete on our own time (in our own branches)

- Initialized applications for `User` and `Task` using `python manage.py startapp app_name`

	- This would then create a folder called `tasks` for the `Task` application in the `backend` folder that came from the app being initialized. 
		- This contains all the task specific application files such as `models.py`, `views.py`, `admin.py`...
	- Similarly, we would create a folder called `users` for the `User` application in the `backend` folder that came from the app being initialized. 
		- This contains all the user specific application files such as `models.py`, `views.py`, `admin.py`...


