---
sort: "3"
---
## What are we Building?

This note covers a thorough overview of how to create an single Django application from scratch. Our ultimate goal would be to render an HTML page to the users browser. The application will be a tours management system that will help us manage tours, destinations, and bookings across Asia. 

## Project Setup

> [!note]
>  Refer to [[Setup and Installation]] and [[UV - Package and Project Manager]] for a detailed overview of how to setup a Django project. 

- I will be referencing the above two notes to initially set things up using `uv`:

	- Create a virtual environment and generate a `./venv` folder in my project directory.

	- Activate my virtual environment 

	- Install Django (and its dependencies) within the virtual environment when it is activated

	- Once Django and all its dependencies are installed, I will use `django-admin` to create a new Django project and generate a `./worldtour` folder. 

	- Once the `./worldtour` folder has been generated, we still have to create a **Django application within the project folder** using `python manage.py startapp app_name`

		- Once you have changed to this directory, you can create as many Django applications as you want (as apps get bigger).

	- The name of the **Django application is usually different from the Django project** (`./worldtour`). We will call our Django application `asiatoursagency`.

`asiatoursagency` is the Django application that will be responsible for managing tours in **Asia**. Other Django applications can be created that manage tours in other regions. 

## Files in `./asiatoursagency`

- ``init.py``: Will be an empty file. This is the way in Python to treat a directory as a Python package. This allows Python to load modules from it. 

- ``admin.py``: Used to register our applications models with **Djangos Admin interface**. In this way, Django can provide a user friendly way to interact with the data models directly in the admin interface. 

	- Where the developer is able to customize how the applications models (database tables) are displayed and managed with the admin interface. 

>[!note]
> Refer to [[Django Admin]] to learn more about Django's admin interface. 

- `tests.py`: Used to write **unit tests** for our applications functionality. 

- `views.py`: Handles the `HttpRequest` and `HttpResponse` logic for our application. 

	- This is where you define **different functions or classes as views**. 

	- These functions/classes will receive web requests and return web responses. 

	- Access the data needed to satisfy requests via `models.py` and then delegate the formatting to the templates. 

>[!note]
>Since `views.py` will need to access the data from `models.py` in order to satisfy an `HttpRequest`, the **MVT (Model-View-Template)** actually goes from *View-Model-Template*. 

## **`apps.py`** - Django Application Config File

`apps.py`: The main config file for our Django application. Contains a class which has the name of our application. It imports the `AppConfig` module from `django.apps`. 

- This is where we can change the various settings of our Django application. Before running the webserver, Django will reference this file to see what to execute. 

- Each Django application has its **own configuration class**. Therefore, if you create another Django application called `./africatoursagency`, it will have its own config class called `AfricatoursagencyConfig` which will store this applications specific settings. 

- **`settings.py` linkage**: `INSTALLED_APPS` in `settings.py` needs to be updated whenever we **create a new Django application**. There are two ways to link `settings.py` with `apps.py` shown in the code below: 

### Code in `apps.py`

```python
from django.apps import AppConfig

class AsiatoursagencyConfig(AppConfig):
    name = 'asiatoursagency'
```

 `name = asiatoursagency`: the name of our Django application which matches our directory 
 
### Code in `settings.py` - Method 1

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'asiatoursagency', # one way to link is to simply append the name of our app to this list.
]
```

### Code in `settings.py` - Method 2 

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'asiatoursagency.apps.AsiatoursagencyConfig', #another way is to specify the name of our apps config class 
]
```

Both methods tell Django that our application is inside `INSTALLED_APPS`.

## **`models.py`** - The Core Django Database

`models.py`: Where you define the **core database functionality (data models)** in your application.

- Each class in `models.py` is a **Database table**

- Each attribute in each class in `models.py` represents **Database fields**

>[!note]
>Refer to [[Database Setup]] for an in-depth overview of Database setup, Refer to [[Adding Database Records]] for an in-depth overview of adding database records, Refer to [[Displaying Database Records On The Browser]] for an in-depth overview of displaying database records. 

## `migrations` Folder - How Django Stores Changes to our Model

Migrations in Django are Python files that contain instruction to propogate the changes you made in `models.py` to your database schema. 

- When you modify `models.py` (add a field, or delete a record), Django uses `migrations` to **synchronize the database itself with your updated Python models**

- Each Python file in `migrations` is a **timestamped file** that contains specific details about each change that is made to the database. 

## **`views.py`** - Adding `HttpResponse` Functionality 

When a client sends an `HttpRequest` to the webserver requesting data, the webserver sends an `HttpReponse`. When the client receives that response, the HTML page will be rendered on the client-side. 

```python
from django.http import HttpResponse # imports the HttpResponse module from django.http
```

Next, we need to create a function called `index` that will take in as its argument an `HttpRequest` (could be of many methods).  The function will return a `HttpResponse`with the message (string) we want rendered on the page.

>[!note]
>`HttpRequest` methods include: `GET`, `POST`, `PUT`, `DELETE`.... These methods specify how data should be sent to the webserver. 

- If no `method` for an `HttpRequest` is specified, the default is `GET`. 

- `GET`: An `GET` request **retrieves data** from the webserver and renders it on the page. 

```python
def index(request): #request is a GET request
	return HttpResponse("Asia Tours Agency")
```

>[!warning]
>This is NOT the best practice when adding `HttpResponse` functionality. In practice, we usually create a `./templates` folder. Inside this folder, we create an `index.html` with HTML code written in the DTL. 

- Refer to [[Displaying Database Records On The Browser]] for more details. 

## Creating An ``urls.py`` File Within Our Django Application

- We need to create a new `urls.py` for our **Django Application** and routing. 

- We already have a `urls.py` for our **Django project** but we need to create a new one for our application. 

	- Whenever we add a new Django application, its essential we create a new `urls.py` file separate from our project folder. 

### Code in `urls.py` on the application level

We import `views.py` into `urls.py` on the application level for routing. We need to map a URL pattern the user types into their browser to the `index()` function in `views.py`. This is so when a pattern matches to this view, an response of `"Asia Tours Agency` will be displayed to the user.

- Also define a **list of URL patterns** that could match to the users inputted `HttpRequest`. (a list of all the URLs the user wants to navigate to)

	- Lays out all the **available routes in our application**.

- `path()` takes in a `route` and a `view` as arguments. The first argument is the pattern that matches to the inputted `HttpRequest`. The second argument is the corresponding `view` function we want to map it to. 

- Trigger the `index()` function in `views.py` to invoke an `HttpResponse` of `"Asia Tours Agency"`.

```python
from django.urls import path 
from . import views # from the current directory (asiatoursagency), import views.py

# Define a list of URL patterns
urlpatterns = [
	path('', views.index) 
]
```

## Integrating Everything with the `./worldtour` Folder

 Go to `urls.py` within the **Project Directory**. This is the general `urls.py` that will detect paths for our overall Django application and route them to the applications `urls.py` for display on the browser. 

- We want to add a path in `urlpatterns` that allows us to access the `asiatoursagency` application and its `urls.py`. We want to access the applications `urls.py` because it contains a mapping to `views.index` which in turn displays the response. 

### Code in `urls.py` on the project level

```python
from django.conrib import admin 
from django.urls import path, include

urlpatterns = [
	path('admin/', admin.site.urls) #admin interface path 
	path('', include('asiatoursagency.urls'))
]
```

- We use `include()` to access the `urls.py` within the `asiatoursagency` application. 

## Running The Server and Testing

Before running anything, ensure you are in the **project directory** and that `manage.py` is listed as one of the files included.

```bash
python manage.py runserver
```

- Running this command will return a localhost where you can view the Django application. 

> [!note]
> Once this command was run, a `db.sqlite3` database was created in our root directory. 

**Result**: We see "Asia Tours Agency" text displayed on our browser. 

- The terminal also outputs the `HttpRequest` message format that was run when we inputted the `localhost` URL into our browser: 

	- `"GET / HTTP/1.1" 200 17`










