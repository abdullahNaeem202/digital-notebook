## `requirements.txt`

One of the modules that I will need to add to my `requirements.txt` as a result of dealing with date-times in the models I will implement is Pythons `dateutil` module. This module adds many extensions and functionality to the existing `datetime` module in Python. 

You can learn more about `dateutil` here: [[https://dateutil.readthedocs.io/en/stable/index.html]]

```python
asgiref==3.11.1
django==6.0.2
sqlparse==0.5.5
python-dateutil==2.9.0
django-colorfield==0.14.0 # for a colorpicker to assign tasks to colors
```

## ``settings.py`` 

Add `colorfield` to the `INSTALLED_APPS` list in `settings.py` in order to support an interactive color picker. 

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'colorfield',
    'tasks' # added name of application
]
```

## `apps.py`

The `TasksConfig(AppConfig)` class is missing a `default_auto_field`. We should add a default auto field to this file in order to ensure that every model implemented in `models.py` under the `tasks` app will use primary key incrementing by 1.

- `django.db.models.BigAutoField` can also be used to set a integer limit to a much higher value. This will allow each model implemented in `models.py` to have primary key incrementing by 1. 

```python
  default_auto_field = 'django.db.models.BigAutoField'
```
## `models.py`

We will create two models/classes in `models.py`. One will be for the `Tasks` model and the other will be for the `Categories` model. Each of these will have references to existing models/classes such as `User` that we will need to look into.

### Imports

We will be importing `Optional` from `typing` as some of the fields we will define in our models can be `null` if other cases are `false`. For instance, the `parent_task` field in our `Tasks` model is optional if a certain task is standalone. 

We will also be importing `ColorField` from`colorfield.fields` to add a colorpicker with interactive hex coding to our tasks. In this way, the user can easily choose a hex color via the picker instead of manually typing one out. 

```python
from typing import Optional
from colorfield.fields import ColorField

```

### `Category` Model (Class)

Our `Category` model will inherit from the base Django class `Models.model`. `Models.model` is the fundamental Django class for dealing with classes and models in Django.  We will add the following fields to our model: 

- `ID`: an primary key associated with this model. Since this field automatically increments with each new record in the database model, we will be using `model.AutoField` and it will be an integer. 

- `name`: the name of the category. This is a simple `CharField` with `max_length` of `100`. 

- `color_hex`: the hex color of the category. This uses the `ColorField` import from `Django` to implement a color picker. The default value is `#FF0000`.

A `Meta` class will be added to the model for some metadata. One important note to make is the plural form of the word `Category`. Just so that Django does not automatically assume the plural is `Categorys`, we will add a `verbose_name_plural` field to the `Meta` class which will be the proper plural form of `Category`. 

#### Methods 

One required method is to be able to access the `name`of the category for easier testing later on. 

```python
class Category(Models.model): 
	id = models.AutoField(primary_key=True) # primary key
	name = models.CharField(max_length=100)
    color_hex = ColorField(default='#FF0000')
    
    class Meta: 
        verbose_name_plural = 'Categories'
    
    def __str__(self) -> str:
        return self.name # category name
    
```

### `Tasks` Model (Class)

Our `Tasks` model will inherit from the base Django class `Models.model`. `Models.model` is the fundamental Django class for dealing with classes and models in Django.  We will add lists for choices to certain values: 

- Since these choices are constant values, we can add them directly into the class (not as fields but rather values in a list). The format of our choices will be a `list` of `tuples` where each value in a tuple is a `(str, str)`.

`Status`: Can be `Pending`, `InProgress`, `Completed`, or `Cancelled`

`Priority`: Can be `High`, `Medium`, or `Low`

```python
class Task(models.Model):
	  STATUS_CHOICES = list[tuple[str, str]] = [
        ('Pending', 'Pending'),
        ('In Progress', 'In Progress'),
        ('Completed', 'Completed'),
        ('Cancelled', 'Cancelled'),
    ]
    
     PRIORITY_CHOICES = list[tuple[str, str]] = [
        ('Low', 'Low'),
        ('Medium', 'Medium'),
        ('High', 'High'),
    ]
    
    
```





