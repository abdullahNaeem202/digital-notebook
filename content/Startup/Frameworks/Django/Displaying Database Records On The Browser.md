We already saw how to render database records on the **Django shell**, but our overall goal should be how to render the database records **on the browser**.

- We will look into how to render HTML templates on the webpage

Start by setting up the virtual environment and installing dependencies just like before. Make sure the virtual environment is activated for the outer and more general **project directory**. 

- Verify Django is working by running the server:

```bash
python manage.py runserver
```

## Rendering the HTML Template

### Recall `views.py` In Application Folder

In this file, the `HttpResponse` we return is very basic on the webpage when we run the server. It just returns the text: `"Asia Tours Agency"`.

```python
from django.http import HttpResponse
from django.shortcuts import render

# Create your views here.

def index(request):
    return HttpResponse("Asia Tours Agency")
```

Instead of using the `HttpResponse` function, we can use the `render` function:

- `render`: Used to **render HTML on the webpage**. The function takes in two arguments: 

	- The **first is the `HttpRequest`** that is passed to `index()` just like we had with `HttpResponse`. 

	- The **second is the Templates name**. The name of the template will be an HTML page. In most cases, `index.html` is the name of the home page of a website. Therefore, we will render the conventional name `index.html`

>[!note]
>`request` is dynamic as it can be `GET`, `POST`, `DELETE`...

```python
from django.shortcuts import render

# Create your views here.

def index(request):
    return render(request, "index.html")
```

## Adding a `templates/tours/` Folder Within `/asiatoursagency`

When working with Templates, we have to add the name of our template (acts as the homepage) into a separate folder called `templates/tours/`.

- First, create a `templates/` folder inside of `asiatoursagency` (application folder) in the file structure. 

- Second, create a `tours/` folder within `templates/`.

- Third, select the `tours/` folder and crate a new file: `index.html` (should match the name of the HTML page we want to render)

```python
from django.shortcuts import render

# Create your views here.

def index(request):
    return render(request, "tours/index.html")
```

## The Django Template Language (DTL) - `index.html`

Within `index.html`, type in the following boilerplate HTML code:

- Most `index.html` files have this starter code.

**HTML Review**: HTML is a **Static Language**. This means that in HTML, you cannot add or create or modify variables, looping, conditionals, perform operations...

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Document</title>
    </head>
    <body></body>
</html>

```

### Advantages of DTL over regular HTML

With the DTL, you can add looping, conditionals, create functions, and implement basic logic integrated with HTML code. 

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Asia Tours</title> <!-- changed title to Asia Tours -->
    </head>
    <body>
	    <h1> Asia Tours Schedule April 2026 </h1>  <!-- added h1 -->
    </body>
</html>

```

We can test our changes by reloading the server on the localhost, and we should see the changes on our browser (title of the `index.html` and the `h1` heading)

- When we inspect element on Chrome, we can prove to ourselves that we have written a proper HTML file with HTML code. This is constrast to our basic `HttpResponse()` that renders a basic string.

- We no longer a basic string to the HTML page, but rather full HTML code.

## Display All Tour Objects Created Through Our `Tour` Class

**GOAL**: Display all the tour objects (`to1`, `to2`, `to3`...) in our browser now that we can render an full HTML page. 

### Changes we will make in `views.py` - `tours` variable 

Create a`tours` variable: This will store all of the tour objects that in our `Tour` class (database). This variable is storing all the instances of records/rows in our table. We can fetch these records by using `Tour.objects.all()`

- You are getting all of the objects/instances created from `Tour`. 

```python
from django.shortcuts import render

# Create your views here.

def index(request):
	tours = Tour.objects.all() # Fetch all the tour objects from Tour
    return render(request, "tours/index.html")

```

### Changes we will make in `views.py` - Context Dictionary

We will pass a **Context dictionary** from our **view to the templates**.

- In order to link the tour objects we fetch from `views.py` to `templates/`, we need to create a Python dictionary (key/value pairs) that **stores all of the tour objects**.

**Purpose of the Context Dictionary**: a bridge between our Python logic and our layout with HTML.

**Analogy**: The **View** can be though of as a chef at an restaurant, the **Template** is the waiter. The context dictionary is the tray that the chef uses to send the prepared food to a customers table. Without this tray, the waiter cannot show what the chef made. 

### Context Dictionary In Code

- `key`: The name of the objects used in the HTML. Since we are fetching all the objects in `Tour`, use `'tours'` as the `key`.

- `value`: The tours variable that stores all of our `Tour` objects. This is usually the actual data from our database (our main database logic).

- Pass the created context dictionary into `render`. 

```python
from django.shortcuts import render
from .models import Tour # need to import the Tour class from models.py

# Create your views here.

def index(request):
	tours = Tour.objects.all() 
	context = {'tours':tours}
    return render(request, "tours/index.html", context)
```

## Revisiting `/templates/tours/index.html` - Writing DTL

**GOAL**: In `index.html`, we want to **loop over all the tour objects currently instantiated in our database. 

- We can decide how we want the records to be displayed on the HTML page. In this example, we will just display them in a **unordered list**

- Iterate over the `tours` variable created in `views.py`. This is because `tours` stores all of the objects that we instantiated of the `Tour` class.

Since we cannot do any looping logic using basic HTML code, we need to use the **DTL Language** here. 

- In **Regular Python**, we would just do something like `for tour in tours...`. 

	- This means to loop over each row/data record (tour object) in our `Tour` database table. We can treat `tours` as our iterating list as it stores all the records or objects we created.

### DTL Syntax

 In **DTL**, to make the same loop, as above we will use `{% for tour in tours %}`

- This is looping over the same data as in the normal Python code above.

- Using `{` and `%` as the syntax. 

- Since we are in an unordered list `<ul>`, each **database record or row** will be its own **list item**. So within the loop and within the `<li>`, we will display each `tour` record.

	- Using `{{` as the syntax to encompass the `<li>`

>[!warning]
>Make sure to **end the for loop** by surrounding the `end` statement with `{` and `%`.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Asia Tours</title>
    </head>
    <body>
        <h1>Asia Tours Schedule April 2026</h1>
        <ul>
	        {% for tour in tours %}
		    <li>{{tour}}</li>
		    {% endfor %}
        </ul>
    </body>
</html>

```

## Final Result On Our Browser

Once we refresh, we see all our changes inside of our web browser. It shows the same thing it showed in the Django shell. Refer to [[Adding Database Records]] for more details. 

- **We have successfully displayed all the data stored in our database in HTML**.

If we want to add a new `tour` object like `to3`, we can open the Django shell and add the data record and then follow this process to display the new record easily on the browser.

### Adding A New Data Record 

```bash
python manage.py shell
```

```bash
from asiatoursagency.models import Tour # import Tour class
to3 = Tour(origin_country = "India", destination_country = "Dubai", number_of_nights = 14, price = 1600) # create the record
to3.save() # save to the database
to3 # display in the shell
```

**Now run the server again (on a new port if needed)**:

```bash
python manage.py runserver
```

Once we refresh, we immediately see our new data record displayed on a new line in the browser. 

