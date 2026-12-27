---
sort: "1"
---
**Pre-reqs**: Since Django is a *Python* web development framework, we will need to have Python installed on our machine before we can set anything up using Django. 

## Installing Django and Setting Up A Virtual Environment

Setting up a virtual environment is always a good idea when installing project dependencies in order to make sure that all our dependencies for our specific project that use Django do not clash with anything else. 

>[!note]
> Refer to [[UV - Package and Project Manager]] to learn more about virtual environments and using the package manager `uv` to install Django.

- Since Django is a `backend` tool, it is a good idea to setup a `backend` virtual environment and activate it before continuing. 

```bash
cd backend #cd into a backend folder (outermost folder)
```

```bash
uv venv # creates a ve for the backend (./venv folder)
```
 
 - All of our Python dependencies (& Python) should be installed into this VE

- Once you run this command, a `./venv` folder is created into the `backend` folder.

```bash
source .venv/bin/activate #activates the backend ve
```

- Once you run this command, Python interpreter will run the entire source file that was generated: `.venv/bin/activate`.

- If correctly activated, the name of the folder or `backend` will be displayed in brackets to the left of the terminal headline: `(backend)`.

```bash
uv pip install django #installs Django (and its dependencies) into our backend ve
uv pip freeze #shows all the packages we have installed on our VE
python -m django --version #check Django version for verification
django-admin --version #alternative way of checking Django version.
```

- `-m`: Tells Python to run Django as the main script. 

- **Django Needs Several Dependencies to Function**: `asgiref`, `sqlparse`, `django`

## Creating an Django Project Using `django-admin`

This command will start a new Django project that is called `myproject`. 

```bash
django-admin startproject myproject
```

This will essentially create a new folder called `myproject` in our root directory. `myproject` contains the following files:

- ``__init__.py``: Signifies to the Python interpreter that the directory should be treated as a Python package. 

- ``settings.py``: Core config file for our Django project. Includes database settings and other key settings. 

	- Also contains our projects `SECRET_KEY` which we dont want to share with anyone outside of our project team members.

	- ``INSTALLED_APPS``: A list that contains all of our installed Django applications. **Whenever we install a new Django application, we add it to this list**. 

	- ``MIDDLEWARE``: Incoming ``HttpRequest`` and outgoing ``HttpResponse``

	- `Database`: where you modify database settings. By default, Django operates with `SQLite3` as its primary relational database system. You can change the engine to `PostgreSQL` or `MongoDB` if needed.

	- `STATIC_URL`: The base URL for static files (images, CSS, JS). Important when rendering CSS and JS in our code. 

- ``manage.py``

	- **Command-Line Utility** that allows the developer to interact with the Django project. 

	- Control-center for running **Django management commands**

	- Typically used when running tests and starting our Django application:

		- ```bash
		  python manage.py runserver # run dev server
		  python manage.py createsuperuser # create an admin user
		  python manage.py migrate # create database tables
		  ```

## `urls.py` - Django URL Dispatcher

- **``urls.py``**: A URL Dispatcher. URL config for our Django project. 

- The role of `urls.py` is to map URLs that are inputted by the user into their browser to **View functions/classes**. 

- When a user visits a URL or types a specific path in their browser, Django will check `urls.py` to decide which code to run. 

>[!note]
>Refer to [[MVT (Model-View-Template Architecture)]] step 2 (URL Dispatcher). Before the ``HttpRequest`` is received by the View from the user, the`HttpRequest` is passed on through `urls.py`.

### Guided Example

Suppose the user enters this example `HttpRequest` (URL) into their browser:

```Code
http://127.0.0.1:8000/admin/
```

Django will process this request as follows:

```code
Browser HttpRequest  
		↓  
Django URL dispatcher (urls.py)
		↓  
urls.py checks patterns in the URL provided  
		↓  
Matches 'admin/' 
		↓  
Runs the admin view  
		↓  
Returns a webpage the user specified
```

### Code in `urls.py`

```python
from django.contrib import admin # imports Django's built-in admin interface (importing admin from the django.contrib package)

from django.urls import path # imports the path module from the django.urls package

urlpatterns = [
	path('admin/', admin.site.urls) # any request that starts with /admin/, map to all the admin URL patterns in admin.site
	
]
```

- `admin.site` is Django's **admin site object**. This object contains many built-in **URL routes** for Django's Admin interface. 

- `urlpatterns` is a list we can modify and change by adding or deleting paths. In the default list, any `HttpRequest` that has `'admin/'`, will be mapped to all the URL routes for the admin interface (which includes dashboard, login page, logout page, user management...).

	- In summary, this means any `HttpRequest` that has `'admin/'` will load the **Django Admin Interface**

- `path` is the primary module that connects URLs to **View Functions/Classes**

```python
path("url/", view_function) # maps the "url/" pattern to view_function

path("home/", views.home) #maps the "home/" pttern to views.home

path('', views.home) #maps the empty string pattern to views.home (example request might look like http://127.0.0.1:8000/)

# views.home means call the function "home" in the file views.py
```

>[!note]
> Refer to [[Django Admin]] to learn more about Django's built-in Admin interface. 

## **`asgi.py`** - Django Asynchronous Server Gateway Interface 

``asgi.py``: A bridge that allows Django to function with **Asynchronous features (web sockets, real-time applications...)**. Entry point for `ASGI` applications. 

- Allows Django to handle real time applications and interaction (live updates or chat).

- Enables Django to stay responsive and handle multiple requests at the same time. 

- `ASGI` allows many servers like `Uvicorn`, `Daphne` to run Python frameworks like Django. 

### Guided Example

Suppose the user enters this example `HttpRequest` (URL) into their browser:

```code
https://example.com/
```

Django will process this request as follows:

```code
Browser HttpRequest
   ↓
ASGI server (Uvicorn / Daphne)
   ↓
Django application (Asgi.py)
   ↓
Django urls.py for dispatching
   ↓
Views.py
   ↓
HTML response
    ↓
Browser for display
```

### Code in `asgi.py`

```python
import os
from django.core.asgi import get_asgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings') # Django will use these these settings file for the project

application = get_asgi_application() # creates the ASGI Application Object
```

- `os.environ.setdefault`: By using this, Django knows database configuration, middleware, static file settings. This links ``settings.py`` to Django. 

- ``application``: An object that loads Django and prepares the `HttpRequest` and `HttpResponse` systems. 

	- Servers like `Uvicorn`, `Daphne` **run the Application object** to handle requests.

## **`wsgi.py`** - Django Web Server Gateway Interface 

``wsgi.py``: `WSGI (Web Server Gateway Interface)` is a standard interface between the webserver and Python web applications. Entry point for `WSGI` applications. 

- Allows Django to **communicate with a web server**

- `WSGI` allows many servers like `Gunicorn`, `Apache` to run Python frameworks like Django. 

### Guided Example

Suppose the user enters this example `HttpRequest` (URL) into their browser:

```code
https://example.com/
```

Django will process this request as follows: 

```code
Browser HttpRequest
     ↓
Web server (Nginx / Gunicorn / Apache)
     ↓
WSGI interface
     ↓
Django application (wsgi.py)
     ↓
Django URL Dispatcher (urls.py) for routing
     ↓
Views.py
     ↓
HTML response
     ↓
Browser for display
```

### Code in `wsgi.py`

```python
import os 
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings') # Django will use these these settings file for the project
  
application = get_wsgi_application() # creates the WSGI Application Object
```

- `os.environ.setdefault`: By using this, Django knows database configuration, middleware, static file settings. This links ``settings.py`` to Django. 

- ``application``: An object that loads Django and prepares the `HttpRequest` and `HttpResponse` systems. 

	- Servers like `Apache` **run the Application object** to handle requests.

## Creating an Application Within A Django Project 

Once you have setup a `myproject` directory that contains `manage.py`, we can create an Django web application.

> [!note]
> Normally, developers create **Different Django Applications** within a project. A larger project is usually divided into smaller Django applications. 

```bash
cd myproject # Change directory to 'myproject' (now manage.py is included)

python manage.py startapp myapp # start the Django application 

python manage.py runserver # runs the development server on a localhost
```

- `myapp` is the name of our Django application. You can change it to whatever you want. 

- `python manage.py startapp myapp` will generate a `./myapp` folder within our overall Django project folder. 

- `python manage.py runserver` will run a dev server on your machine using a localhost. **THIS SHOULD NOT BE USED IN A PRODUCTION SETTING**





