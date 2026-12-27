## Running the Default Python Interpreter

```bash
python # runs the python interpreter (can write code and it runs)
```

- By running `python`, you can launch the Python interpreter where you can run small pieces of Python code (like expressions, functions, print statements...)

## Running the Enhanced `IPython` Interpreter

- This is the more enhanced version of the regular Python interpreter

### Advantages

- Provides a rich architecture for interactive computing with a powerful shell

- Has Jupyter support

- More powerful for parallel and distributed computing

-  Has autocomplete and tab checking 

- You are able to run code from many different programming languages including JavaScript, SQL, Ruby using **magic functions/commands**. 

- **Can store and manage results of high level terminal commands in Python   variables with the `!` prefix**

```bash
uv pip install ipython #install the dependency into the VE
ipython --version # verify it is installed
ipython # runs the ipython interpreter
```

```
Python 3.12.10 (main, May 30 2025, 06:07:20) [Clang 20.1.4 ]
Type 'copyright', 'credits' or 'license' for more information
IPython 9.10.0 -- An enhanced Interactive Python. Type '?' for help.
Tip: You can use `%hist` to view history, see the options with `%history?`

In [1]:
```

``In [1]``: This means that `ipython` needs an input from the developer

`Out [1]`: This means that the output of ``In [1]`` is printed here

```bash
>> In [1]: 1 + 1
>> Out [1]: 2
```

## `ipython` Autocomplete Feature

When you type a function or method in the input, `ipython` will provide for you a list of all the possible choices you have to autocomplete. 

- Autocompletion ranges from providing suggestions for how to creating database tables, filtering techniques, array construction, token generation with LLMs...

- `CTRL+C` to exit the current autocomplete suggestion

- `up key` to swipe through the different autosuggestions

- `TAB` to view a list of all options to autocomplete

## `iPython` Important Prefixes

### `%`(Line Magics)

Line magics are special functions built into `iPython` that provide easy functionality within the Python environment.  Functions or features that provide special function that is not available in regular Python.

- Single line scope (very fast and efficient)

- Use it when you want to call or use a function without having to type proper Python function syntax 

```bash
 # applying time() function on sum() to get a timing of this code.
 
%time sum(range(100000))
```

###  `!` (Shell Specific)

Shell specific commands tell Python to run the single line of code exactly as it if it was typed into a regular command line interface. 

- Single line scope (very fast and efficient)

- Use it when you want to do file management in your project like installing dependencies, making directories...

```bash
!pip install django
!mkdir dir_name
```

### `%%` (Cell Magics)

More broad commands that have a larger scope. Instead of a single line of code, they focus on an entire code block. Put it at the top of a cell

- Multi line scope 

- Everything below the cell magic is treated as an input for a **specific language**

- Use it when you want to write Python files, run different languages like `HTML`, `R`, `SQL`.

## Example - `ls` with `iPython` vs `ls` on the Basic Command Line

`ls` is inherently a **Command Line Interface** tool and is not able to be run with basic Python syntax. 

### With `iPython`

-  We can use **magic commands** using `%` to provide an alias for `ls` in our Python environment that runs on the Python interpreter level.

- Typing `ls` will give us the same result as typing `%ls` in `iPython` because `iPython` assumes you want to run a system-level command, not a Python level command. 

**With `iPython`** the output of `ls` is a lot more detailed as it shows the specific folder you are in and what subfolders are contained within it, it is also color coded. 

```bash
>> In [2]: ls
asiatoursagency/ db.sqlite3       manage.py*       worldtour/

>> In [2]: %ls # % is declaring a magic command/function
asiatoursagency/ db.sqlite3       manage.py*       worldtour/

>> In [3]: myfiles = !ls #! is used to capture the results of a shell command into a list

>> In [4]: myfiles #output the myfiles list 
>> Out [4]: ['asiatoursagency', 'db.sqlite3', 'manage.py', 'worldtour']
```

### With Regular CLI

- The output of `ls` is very basic as it just shows basic text of each component in the current directory and cannot be stored or captured in a variable. 

## Django Shell - Where we Add Records Into Our Database 

The **Django Shell** is very similar to `iPython` but more specific to our Django application. This is where we will add records to database tables in `models.py`. Before running the Django shell, ensure that we are in the directory that contains `manage.py` and our virtual environment is active. 

First, exit `iPython` by typing `CTRL+D` and then pressing `y`.

```bash
python manage.py shell
```

## Importing the `Tour` class and Instantiating Objects (OOP)

We now need to **import the `Tour` class from `models.py`**

- In this way, we can instantiate the `Tour` class by creating an object called `tour1`. `tour1` will be one record or one row in our database table `Tour`.

	- Each `Tour` class object will have an `origin_country`, an `destination_country`, `number_of_nights`, and `price` and will be one record in our database table. 

```bash
# imports the Tour class from models.py in our application folder

>> In [1]: from asiatoursagency.models import Tour

# Once imported, instantiate a Tour class object (to1) 
# with specific values for each class attribute

>> In [2]: to1 = Tour(origin_country = "Japan", destination_country = "China", number_of_nights = 10, price = 1500)

```

## Accessing Information In Our `to1` Object

```bash
>> In [3]: to1.origin_country
>> Out[3]: "Japan"

>> In [4]: to1.destination_country
>> Out [4]: "China"

>> In [5]: to1.number_of_nights
>> Out [5]: 10

>> In [6]: to1.price 
>> Out [6]: 1500

>> In [7]: to1
>> Out [7]: <Tour: Tour object (None)> # not very helpful for us
```

- We want to get a clean view and display of the `to1` object of our `Tour` class **in our Django shell**

## ``__str__(self)`` Method in `models.py`

To get a clean display, we need to create a **``__str__(self)``** method inside the `Tour` class. 

- This acts as a string representation of **all the tour objects (records of the `Tour` class)** we will add to our `Tour` database table

- `self`: `self` is a common argument for all special functions in Python. **It pertains to the object itself (such as `to1`, `to2`, `to3`...)**.

- The string method will return a **formatted string** that gives us a clean display of all the information in the `to1` object

>[!note]
>`self.id` is not specified in `models.py`. This is fine as it was automatically created by `migrations` and Django will handle the primary key (also increment it for you each time you add a new record).

```python
from django.db import models

# Create your models here.

class Tour(models.Model):
    origin_country = models.CharField(max_length=64)
    destination_country = models.CharField(max_length=64)
    number_of_nights = models.IntegerField()
    price = models.IntegerField()
    
    # This is a string representation of the tour records we create
    def __str__(self): 
		return (f"This data records ID is: {self.id}: travelling from 
		{self.origin_country} arriving at {self.destination_country}, 
		{self.number_of_nights} nights for ${self.price}")
	    
```

## Testing Display in The Django Shell

>[!warning]
>The changes we made will not be applied immediately to our shell, we need to refresh it by exiting and then restarting the shell and importing everything again. 

- We also need to recreate the `to1` object which was a data table record of the `Tour` class.

```bash
python manage.py shell

>> In [1]: from asiatoursagency.models import Tour # imports our new changes

>> In [2]: to1 = Tour(origin_country = "Japan", destination_country = "China", number_of_nights = 10, price = 1500)

# Once any final changes to the tour object have been made, save the changes to the database 

>> In [3]: to1.save() 

# can access values same as before

>> In [4]: to1.destination_country
>> Out [4]: China

>> In [5]: to1.price 
>> Out [5]: 1500

# final display 

>> In [6]: to1 # shows the proper formatted display of our to1 record (object)
```

`.save()`: Django shell tells the database that any changes you made to the `Tours` class and its corresponding objects or records are final. You are committing to the changes and applying them to the database. 

## Adding Another Data Table Record

In Django shell (already imported formatting changes):

- Creating a new object of the `Tour` class (`to2`) with new values

- This adds a new database table record or row into our `Tour` database table

>[!note]
>Make sure to `.save()` `to2` as otherwise the primary key `id` will not automatically increment for our new database table record.

```bash
>> In [1]: to2 = Tour(origin_country = "Canada", destination_country = "South Korea", number_of_nights = 8, price = 1400)

>> In [2]: to2.save() # save changes made to to2 to the database 

>> In [3]: to2
```

