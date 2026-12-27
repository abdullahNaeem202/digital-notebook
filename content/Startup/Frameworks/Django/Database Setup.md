We will now learn how to use models to represent the data we want to store within our Django application: `asiatoursagency`


 ## Project Setup

>[!note]
>Refer to [[Setup and Installation]] and [[UV - Package and Project Manager]] for a detailed overview of how to setup a Django project. The steps here are exactly the same as outlined in [[Creating an Example Django Application]].

Once done, we should have a active Django application setup as well as an Django project folder created. We will start by copying all the code we initially setup in our initial Django application at [[Creating an Example Django Application]].

## `models.py` - Creating a Database Table (Structure)

**GOAL**: Model a tour that goes through various destinations across Asia 

- We will create different database tables as Python classes and attributes within these classes to create our database

```python
# creates a class called Tour that inherits from models.Model
class Tour(models.Model) 
```

`models.Model`: Provides a structured way to define the fields and the behaviour of our database. This is required as an argument for **any class** in `models.py` that acts as a database table.

- **We inherit from this base Django class when creating our Tour class (Tour Table)**

## Adding Class Attributes (Adding Data Table Fields)

Once we have the `Tour` class created, we can add attributes to this class which will act as the **fields (columns) in the `Tour` database table**. These fields should be **modelling a vacation/tour**.

Some example columns (attributes) are: 

- Origin Country 

- Destination Country

- Number of Nights 

- Tour Price 

```python
# created 4 different fields (attributes) in the Tour data table (class)

class Tour(models.Model):
	origin_country = models.CharField(max_length = 64)
	destination_country = models.CharField(max_length = 64)
	number_of_nights = models.IntegerField()
	price = models.IntegerField()
```

`origin_country` & `destination_country`: Fields or attributes that holds strings that represent the name of the country the customers will travel to and from for the tour. 

- `models.Charfield` is a field type from the `models` module that is used to store **short to medium length strings of text** as values of data tables fields. 

- Specifying the max length of the string value to be `64` characters (SQL Constraint).

`number_of_nights` & `price`: Fields or attributes that hold an integer that represents the number of nights the tour offers.  

- `models.IntegerField` is a field type from the `models` module that is used to store integers as values of data table fields. 

> [!note]
> Having a `Tour` class in `models.py` lets you manage the data table records in Python without having to write raw SQL code and database operations. 

## Instantiating the `Tour` Class By Creating an Object (`Tour1`)

- We need to **instantiate the class** before we do any **CRUD(Create Read Update Delete)** related tasks to the database. 

- Example: We might instantiate an object of the `Tour` class called `Tour1`. 
	- `Tour1` might have `origin_country == "Japan"`
	- `destination_country == "China"`
	- `number_of_nights = 7` 
	- `price = $1500` 

- `Tour1` is a Python Object representing a row in the `Tour` table. 

**ORM (Object Relation Mapping)**: Django has a built-in ORM framework that takes care of all the **CRUD tasks related to database management and database tables**. Using the ORM, we can create records, update records, delete records... in a table.

>[!note]
>Refer to *placeholder* to learn more about adding database records, and *placeholder* to learn more about displaying database records. 

As our application gets bigger and we add more tours, we will likely update `models.py` to add more database tables for each new tour. This means that `models.py` can get very large. 

## The `migrations` Folder 

**Purpose**: Django uses the `migrations` folder as a way of propagating the changes we make to `models.py` to the database schema. 

- Whenever we do a CRUD operation (add a record, delete a record...) and modify `models.py`, Django will use the `migrations` folder to automatically propogate our changes to our database schema.

> [!warning] 
>  Before creating and applying `migrations`, ensure that the `INSTALLED_APPS` list in `settings.py` is updated with the name of our application as determined in `apps.py`

## Generate `migrations` (Writes Instructions)

Before applying `migrations`, ensure that you are in the directory that contains  `manage.py`.

- `manage.py` will be used to create our `migrations`

```bash
python manage.py makemigrations
```

```text
Migrations for 'asiatoursagency':
  asiatoursagency/migrations/0001_initial.py
    + Create model Tour
```

**Result**: Once this command is run in your terminal, a file called ``0001-initial.py`` is created inside of the `migrations` folder. This created the `migrations` for our `Tour` database table. 

``001_initial.py`` contains instructions for creating the ``Tour`` database table.

### Code in ``001-initial.py``

```python
# from the django.db package, import the migrations and models modules

from django.db import migrations, models


class Migration(migrations.Migration):

    initial = True

    dependencies = [
    ]

    operations = [
        migrations.CreateModel(
            name='Tour',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('origin_country', models.CharField(max_length=64)),
                ('destination_country', models.CharField(max_length=64)),
                ('number_of_nights', models.IntegerField()),
                ('price', models.IntegerField()),
            ],
        ),
    ]

```

``migrations.Migration``: The `Migration` class inherits from the base Django class `Migration` when creating the `migration` for the `Tour` database table. 

`dependencies`: empty as this is the first migration 

``operations``: A list that uses the `CreateModel()` function from `migrations` to **create the ``Tour`` model**. (a list of database operations)

- Django will create a new database table that corresponds to our model structure of `Tour` in `models.py`.

- The name of the model `Tour` is the same as the name of the class `Tour`.

- All the fields that `migrations` created for our `Tour` database table are exactly the same as the ones we added in `models.py` with one big difference. 

	- `id` (primary key): `id` is a field that is autogenerated by `migrations` and it was not included as a field in `models.py` for our `Tour` table. The first record will have an `id` of `1`, the second will have an `id` of `2`...

	- By using `id`, each record in `Tour` will have a unique identifier.

## Applying `migrations` - Creates the Actual Table in our Database

```bash
python manage.py migrate
```

**This command will apply all the migrations to the database and create the actual `Tour` table in our SQLite3 database.**

Django will read our ``001-initial.py`` and execute SQL code behind the scenes similar to the following query: 

- We essentially created a database table via SQLite3

```SQL
CREATE TABLE asiatoursagency_tour (
	id PRIMARY KEY AUTOINCREMENT, 
	origin_country = varchar(64), 
	destination_country = varchar(64), 
	number_of_nights = INTEGER, 
	price INTEGER
)
```














