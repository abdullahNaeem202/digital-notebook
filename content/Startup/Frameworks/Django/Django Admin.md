**GOAL**: How do we add/edit data records into our database tables **without having to open the Django shell every time**? 

- If we had to open the Django shell and use its commands to import the class, instantiate an object with values, save the object to the database, and then run the server to see the change on the browser every time we wanted to add a record, it would be very inefficient. 

- Instead we want to go to somewhere on our application and easily **click and add a new tour object with its values**. We would also like an interface to easily update existing tours too if we want. 

## The Django Admin Site - `admin.py`

Django is designed to allow the interaction of various different data type in a **built in admin interface**. This is a built-in application called `admin`

`admin.py` is where we will register the models that we created in `models.py`

```python
from django.contrib import admin
from .models import Tour # from models.py import Tour

# Register your models here.
admin.site.register(Tour)
```

`admin.site.register()`: used to **register a model with the admin interface**. This is what makes the model visible in the admin panel. 

- **Inputs**: The model we want to register (this is our `Tour` class), essentially this is the database table we created in `models.py`.

- **Main Function**: Iterate over all the database table records (`tours`) that we instantiated of this class

We have now registered our `Tour` class into the `admin` built in application.

- Now we can use the **admin interface** to do many different operations on `tour` objects (add tours, update tours, delete tours...)

## Accessing the `admin` Dashboard

Make sure that you are in the working directory that contains `manage.py`

- After running the command below, you will be prompted to enter a username, a password, and an email address to register you as the admin

- If we enter a short password or not a very strong password, Django will prompt us to change it if we want, but we can bypass this validation step by pressing `y`.

- These credentials will be used to login to the admin dashboard. 

>[!warning]
>On a real Django application that you want to deploy to production, make sure to enter a valid email address and password thats strong. 

```bash
python manage.py createsuperuser # creates a superuser with a login, password, email...

Username (leave blank to use 'abdullahnaeem'): abdullah
Email address: abdullah@test.com
Password: # 1234
Password (again):
This password is too short. It must contain at least 8 characters.
This password is too common.
This password is entirely numeric.
Bypass password validation and create user anyway? [y/N]: y
Superuser created successfully.

```

Once the `superuser` has been created, run the server using: 

```bash
python manage.py runserver
```

## Changes Made to `localhost`

When we initially run the server, we might see the same webpage as before. 

- This includes all the different database records that we added manually using the Django shell and how we formatted the string output using `__str__(self)`. 

Refer to [[Displaying Database Records On The Browser]] and [[Adding Database Records]] for more information.

### So Whats Different?

In your browser search bar, add the following: 

- This will **open the admin interface on your web browser** and create a new `HttpRequest`.

```code
127.0.0.1.port_num/admin 
```

Once you redirect to the above, you will see a **form** prompting you to enter your username and password that we created earlier. 

## Django Admin Dashboard

Django provides this dashboard built in and it is very easy to setup. We can use it to create `tours` (database records), update `tours`, or delete records very efficiently. 

- 1.) On the top bar, you can click on a link to go back to the original webpage (`VIEW SITE`), you can change your password, you can log out, and you can change dark/light mode. 

- 2.) You will see two tables, one will be for our application: `ASIATOURSAGENCY` and the other for authentication and authorization: `AUTHENTICATION AND AUTHORIZATION`

## Adding A New `tour` Object 

### `Tours`

If you click on `Tours` under the application section of the panel, you will see a **UI to select a tour that you want to change/update/delete, or add a new tour**. You can also select the entire database table and delete it if you want. 

- Initially, it will show all the tour objects that we created before in the Django Shell. 

### `ADD TOUR +`

If you click on `ADD TOUR +`, you will see create and add a new tour to the `Tour` class (database). Each field will be shown as a form from which you can enter values for `Origin country`, `Destination country`, `Number of nights`, `Price`. 

Example: We can add values for each field in the form

```code
Origin country: South Korea
Destination country: China
Number of nights: 8
Price: 1250
```

- You can either `SAVE` the current changes, `Save and add another` record simultaneously, `Save and continue editing`.

- Once you click on `SAVE`, a success message pops up saying that the new tour record was added. Each field is correct and follows the format of the f string we created earlier. 

## Creating Additional Users

Under the `AUTHENTICATION AND AUTHORIZATION` table, you can add a new user (assistant working with you on a project). Django will provide instructions in the form on how to do so. 

Once you click on `Users`, a UI will show up that will give you some filtering options. 

- You can **filter by staff status (superuser or not)** or by **staff activity status**

- You can also delete selected users that show up (all users registered from when you first created the admin dashboard will be displayed). 

### ``ADD USER``

Opens a form to add/register a new user.

As you are registering the new user, you can **decide whether or not they have to authentication via a password**. For example, if you choose `Disabled`, they wont have to login with a password, they just have to enter their user. 

- Add a username for this user

- Add a password and validate it for this user

- It might be a good idea to store these usernames and passwords somewhere or if someone else works on the project with you, ask them to keep it safe for their records.

>[!warning]
>If the password for a newly registered user is not strong enough or too similar to the username, Django will make you change it and make it stronger. 

Once the user has been created, you can **edit the users personal information if they want to change it or reset their password**

- You can also change the users permissions to `active`, `staff status`, or `superuser status`

- You can also edit their name or email address.

>[!note]
>`superuser status` if activated, will designate that this selected user has all the permissions listed without explicitly assigning them. `staff status` if deactivated, means that this user cannot access the admin dashboard.

Lastly, you can **view the history** of all recent changes made to this user. 

## Users Logging In to the Dashboard

Once a user has been created, and they have a registered email and password, you can enter their details and log in on their behalf (if you know their credentials).

The permissions of the newly logged in user might be different dependening on what permissions they were given by the superuser

## Groups

We can also create and edit groups in our admin interface. 

### ``ADD GROUP +``

If you click on ``ADD GROUP +``, you can create a new name for the group and change the groups permissions. 

### `AVAILABLE PERMISSIONS`

- In terms of **administration** , you can allow users within a group to add, change, delete, or view a log entry

- In terms of **our application**, you can allow users within a group to add, change, delete, or view a database table record (`tour`). 

- In terms of **authentication and authorization**, you can allow users within a group to add, delete, update, or view permissions among other things. You can also control or whether or not these users can add users themselves

### ``CHOSEN PERMISSIONS``

- Select a permission and move it to this area to make it available for the users in this group. 

Once the group has been created, a message will show up saying that the group was created successfully. All groups will now show under `Groups`.

## Recent Actions

After modifying many details about your application, the home page will display a list of all the **recent actions you undertook**. You can now change database table records, users, or permissions you recently added. 

- You can also click on a recently created `tour` and easily modify its fields.





