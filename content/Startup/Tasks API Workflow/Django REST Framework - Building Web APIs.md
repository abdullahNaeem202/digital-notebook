## What is Django REST Framework 

Django REST Framework is a toolkit and platform in Django for creating basic Web APIs.

- One reason you might want to use this framework is for its customizability and authentication services. 

- It also supports serialization from different data sources to safely and effectively convert your complex data sources into JSON format. 

## Setup and Installation 

To get started with Django REST Framework, you will need to have Python and Django installed on your machine. 

**Install the package with `uv`**:

- Ensure that you are in the projects backend virtual environment before installing any packages 

```bash
uv tool install djangorestframework 
uv tool install django-filter # for filtering support
```

**Once installed, add to the `settings.py` file under `INSTALLED_APPS`**: 

```python
INSTALLED_APPS = [
	'rest_framework', 
	'django_filters'
]
```

Django REST Framework is usually used when you want to build a `views.py` file and test your view functions for specific models you have created in your `models.py` file of your Django project. 

>[!note]
>To learn more about serializers and the specifics of Djangorestframework with our application and the AI planner with the Tasks and Categories section, refer to [[Tasks App - Serializers.py]]

