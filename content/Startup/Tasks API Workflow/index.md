---
title: Tasks API Workflow
---
## Full Implementation and Workflow of Tasks/Categories Model and API

A full run-through of everything involved with the Tasks/Categories model and API I must implement in the `abdullah/tasks` branch of the project. Each of these notes will highlight my workflow and idea structure so that everything remains organized as I write code and learn more about development. 

The `tasks` app had already been initialized at an earlier date (this change has already been committed and pushed to the branch `abdullah/tasks` . 

- Through this, in the directory setup, I have a folder called `tasks/` with all relevant Django files: `__init__.py`, `admin.py`, `apps.py`, `models.py`, `tests.py`, and `views.py`. 

- I also have a folder called `backend/` with all relevant Django files: `__init__.py`, `asgi.py`, `settings.py`, `urls.py`, and `wsgi.py`. 

>[!note]
> The name of the app (`tasks`) has already been added to `settings.py` in the main `backend/` folder of my branch. This was a key step before any development could be done. 


**Notes**: 

**Pre-requisite Knowledge**: Refer to [[Django REST Framework - Building Web APIs]] for a full run-down of Django development in Python. 

- [[Tasks and Categories Model Implementation 1]]: How to implement the `tasks` and `categories` model in `models.py` of the branch `abdullah/tasks`. I will also go over any new dependencies that need to be installed in `requirements.txt` (Specifically for the `Tasks` application)

- [[Tasks App - Testing Model Implementations with PyTest]]: How to write unit tests for various models in Django using PyTest.

- [[Django REST Framework - Building Web APIs]]: What is a Django REST Framework in the context of creating web apis and how to set it up in a Django project. 

- [[Tasks App - Serializers.py]]: What are serializers in Python and how do they connect with the "Tasks" model? 






