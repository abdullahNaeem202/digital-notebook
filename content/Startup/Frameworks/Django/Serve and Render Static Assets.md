## What Are Static Assets?

These are usually CSS files **for styling, adding Javascript for functionality, or images on a website**. These files enhance the appearance or interactivity of webpages. 

**Static**: The files are not **dynamically generated** by the webserver.

### Dynamic HTML vs Static Files

- In **Dynamic HTML**, Django must generate on the fly for every `HttpRequest` sent. This can be a bit slow especially if there is a lot of HTML content. 

- In **Static Files**, pre-written assets get sent to the users browser exactly as they are and so Django does not need to fetch them and generate every time. 

## CSS vs Javascript

| CSS                                                    | JavaScript                                                | Images |
| ------------------------------------------------------ | --------------------------------------------------------- | ------ |
| Defines the layout and styles of your webpage content. | Provides interactivity and dynamic behaviour (animations) |        |
## Why Does It Matter to Serve and Render Static Files?

### Consistency

- An applications branding or styling should be maintained across all webpages by loading CSS stylesheets and displaying images 

- We should follow one style when designing our application 

### Performance

- **Optimized Static Files** remove the need to fetch styles and scripts repeatedly

- This greatly improves load time and helps with efficiency 

### Interactivity 

- Being able to add JavaScript code into your Django application provides users with a way to interact with the webpage and add dynamic content.  

- Users are better engaged with what you are offering on the application. 

## Django's Approach to Static Files  

### Static Files Storage - Project Level

``STATICFILES_DIRS`` - This is a setting that you can modify in your `settings.py`

- Specify where the static files are going to be in the project repository 

- Django will look at the settings for static files and where they are stored in the overall project folder, not just the application folder

### Templates and URL Tagging

- We use the DTL to create and work with templates in Django 

- Refer to [[Displaying Database Records On The Browser]] for more details. 

- We use the `{` and `%` syntax in the DTL and add the code into our HTML file as a way for base HTML to have more functionality like looping, conditionals...

	- `{% load static %}`: Used to reference the **static files dynamically in HTML templates**. Djangos template engine will now load the tools needed to resolve static files for your HTML document. 

### Templates and Static Files Without DTL

 We would have to hardcode the path to our static file (CSS stylesheet) in our HTML document like this: 

- This would be very inefficient as every time we add a new static file (new CSS stylesheet or image), we would have to add a explicit link into our HTML document

```html
<link rel="stylesheet" href="/static/css/style.css"> <!-- links to external css stylesheet (in index.html)
```

## `./django_app/static`

Create a folder called `./static` inside of our **application folder**. In this folder, we create **all of our static assets** (CSS stylesheets, javascript code, images...)

### `./django_app/static/styles`

- `./styles` will contain our CSS stylesheets for styling our application. 

### `./django_app/static/images`

- `./images` will contain our images that we want to display on our application. 

### `./django_app/static/js`

- `./js` will contain our JavaScript code to add functionality into our Django application. 

> [!note]
> Within our Django application folder, also create a `./templates` folder like we have seen before. Inside `./templates`, also create a folder which is the name of our application: `./templates/django_app`. This is where we all add our `index.html` and DTL code.

## Config Setup in `settings.py`

We will configure everything in `settings.py` so that Django can understand where our Static Files are located. 

First, enter the name of our application inside `INSTALLED_APPS`

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django_app' # name of our application
]
```

### `STATIC_URL`

`STATIC_URL` is a variable inside of `settings.py` which is the base URL that serves **all of our static files**.

- All of our CSS stylesheets, JavaScript code, and images will be accessed using this base path. 

```python
STATIC_URL = 'static/'
```

### `MEDIA_URL`

`MEDIA_URL` is a variable inside of `settings.py` which we can add (not default). This is the base URL that **serves all of our media files (user uploaded content)**.

- All images that are uploaded by users (like profile pictures, or  document uploads) will be accessed using this base path. 

```python
MEDIA_URL = 'images/'
```

### `STATICFILES_DIRS`

`STATICFILES_DIRS` is a tuple that contains all of the paths to directories within the project. This helps Django locate where all of our static files are in our project. 

Import the `os` module at the top of `settings.py`

```python
STATICFILES_DIRS = (
	os.path.join(BASE_DIR, 'static'), #additional directories where django will look for static files
)
```

- We need to join the already created `BASE_DIR` path with the `./static` folder path we just created inside our application folder. This keeps our static files organized within our `./static` folder.

>[!warning]
>Make sure to add the comma at the end as it is needed for a tuple

### `BASE_DIR`

```python
BASE_DIR = Path(__file__).resolve().parent.parent
```

- `Path`: is the name of a class that is imported from `pathlib`. Offers a OOP approach to file systems and paths. 

- `__file__`: is a built-in variable that provides the path to our current script (`settings.py)

- `.resolve()`: a method that operates on `Path`. Returns the **absolute path** of the file (`settings.py)

- `.resolve().parent`: the parent of the absolute path pointing to `settings.py` which is `./django_project`

- `.resolve().parent.parent`: the parent of `./django_project` which is `./django_project` which is our main project directory

```bash
python # opens the python interpreter
import os 
base_dir = os.getcwd() # gets the current working directory 
print(base_dir) # returns the path for BASE_DIR
```

## `views.py` - Rendering the HTML Template

- We have to link ``views.py`` with our template file which is `index.html` so that Django can render our HTML document

- Recall, we are creating a `index()` function for the **main page of our application** which takes in a `HttpRequest` and renders the request by pointing to `index.html`

- Refer to [[Displaying Database Records On The Browser]]

```python
from django.shortcuts import render

# Create your views here.
def index(request)
    return render(request, 'django_app/index.html')
    
```

## `urls.py` On The Application Level

- Refer to [[Creating an Example Django Application]]

- Recall, when we add a view function to render HTML content to our webpage, we have to add a `urls.py` file to our application folder for routing. This is where we create our `URL_Patterns` list and invoke our `index()` function in `views.py`.

```python
from django.urls import path

from .views import index

urlpatterns = [
    path("", index, name="index"), # on an empty route, invoke the index function
]

```

## `urls.py` on the Project Level

- Add a `urlpatterns` path inside the list which points to the empty string that matches the string in the other `urls.py`.

	- We need to `include()` the `urls.py` that is inside our application folder. 

	- `include("django_app.urls")` will link the `urls.py` in the project level to the `urls.py` in the application level. 

```python

from django.contrib import admin
from django.urls import include, path

urlpatterns = [path("admin/", admin.site.urls), path("", include("django_app.urls"))]
```

## `index.html`

Its very important that for **any of our HTML files in our project**, that we begin the file with `{% load static %}`

- `{% load static %}` tells Django that for this `index.html`, load all the static assets that will be stored in `/static`

Additionally, copy and paste or add the basic HTML boilerplate that is default for any HTML file.

```html
{% load static %}
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Django Is Awesome</title> <!-- can change the title tag -->
    </head>
    <body></body>
</html>

```

### Linking CSS Stylesheets with `index.html` - Normal Way

If we have external CSS files (`styles.css`) in our project for styling, we would need to link the file using `<link>` in our `index.html` as follows:

- This is without the use of DTL

- This code will define the relationship to be a stylesheet and specify the reference to the file by providing the name of the stylesheet: `styles.css`

```html
<link rel='stylesheet' href = 'styles.css'>
```

### Linking CSS Stylesheets with `index.html` - DTL

Using DTL, the `href` changes: 

- We need to specify the exact location of our `styles.css` file within our `/static` folder using `%` and `{` syntax.

- Consequently, we need to add a file called `styles.css` inside of `static/styles`.

- With this syntax, the horizontal reference points to the `/static` folder, within that it points to the `/styles` folder, and within that it points to `styles.css`. 

```html
<link rel = 'stylesheet' href = "{% static 'styles/styles.css' %}">
```

### Linking JS Files with `index.html`- Normal Way

If we have files that contain JavaScript code and we want to link them with `index.html`, we would use the `<script src = ...>` tag and do the following: 

- This code will provide the path of your `.js` file in your project to `index.html`

```html
<script src = 'path_to_.jsfile'></script>
```

### Linking JS Files with `index.html`- DTL

Using DTL, the `src` path changes:

- We need to specify the exact location of our `.js` file within our `/static` folder using `%` and `{` syntax. 

- Consequently, we need to add a filed called `script.js` inside of `'static/styles`.

```html
<script src = "{% static 'js/script.js' %}"></script>
```

### Linking Image Files with `index.html` - Normal Way

If we have files that contain images and we want to link them with `index.html`, we would use the `<img src = "..." alt = "...">` tag and do the following: 

- This code will provide the path of any images in your project to `index.html`

```html
<img src = 'path_to_img' alt = 'alternate_name'>
```

### Linking Image Files with `index.html` - DTL

Using DTL, the `src` path changes: 

- We need to specify the exact location of any `.png` images within our `static` folder using `%` and `{` syntax .

- Consequently, we need to add any image file we want (such as `dlogo.png`) inside of `static/images`.

```html
<img src = "{% static 'images/dlogo.png' %}" alt = "Django Logo">
```

### Adding to the `<body>` Element

```html
<body>
	<h1> Welcome to Django </h1>
	<p> Django makes it easier to build better web apps more quickly and with less code! </p>
	<script...>
	<img...>
</body>
```

## Running The Django Server

When we run the Django server, we will see our heading tag, the title of our webpage, the paragraphs we wrote, and the image we saved. 

```python
python manage.py runserver 
```

## `styles.css` - Adding Styling

Right now, our webpage is very basic as it has no styling or JS functionality added. We can change that by adding some styling into `styles.css`

- Change the font type of the heading, and paragraph

- Add a background color to the heading, paragraph, and image - in this case, we will make it a variant of white. 

- Add a text color to each of the heading and the paragraph (dark gray). 

- Make each of the heading and the paragraphs aligned in the center. Add a padding of 20px from all sides to each element in body

- Change the size of the image by changing the width to 300 pixels

```CSS
body{ 
	font-family: Arial, sans-serif;
	background-color: #f4f4f4; 
	color: #333
	text-align: center;
	padding: 20px; 
}

img {
	width: 300px;
}
```

## `script.js` - Adding JavaScript Code

- `document.addEventListener()` is a method in JS that is used to **listen for events on the webpages document**. 

	- "When this event happens, run the provided function"

	- Some common events in JS include: `click`, `keydown`, `DOMContentLoaded`, `mousemove`...

	- `alert()` is a function that can be used if needed. This function provides an alert popup with a message when a certain event happens on the webpage. The user can interact with this dialog and dismiss it. 

*Example*: When the user **clicks anywhere in the document**, the following `console.log()` statement will be run: 

```js
document.addEventListener("click", function () {
	console.log("The document was clicked");
});
```

*Example*: When the **HTML page is fully loaded**, then log this statement to the console:

```js
document.addEventListener("DOMContentLoaded", function () {
	console.log("The HTML page was loaded");
});
```

When the HTML page is fully loaded, then **provide an alert saying that the page was loaded successfully**. This will show as a popup in your browser: 

```js
document.addEventListener("DOMContentLoaded", function () {
	alert("The HTML page was loaded succesfully!");
});
```

## `./static` Folder Location 

>[!note]
>You can put the `./static` folder inside of the main application folder (`./django_app`) OR you can put it in the overall parent project folder (`./django_project`). Either way, Django will correctly load all the static assets and everything will work fine. 

- Django will check in the `BASE_DIR` path that we specified in `settings.py` for the `./static` folder, but if it isnt found there, then Django will check the main application folder. 

