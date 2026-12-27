## Why Authentication in Django? 

Django has many built-in methods and tools that allow us to create forms to create login, logout, and registration functionalities. Authentication is essential to allow any new user to register or for a returning user to securely log in and manage accounts/access resources. We can make it easy for users to register without having to create a new `superuser` every time.

- Authentication support is handled by a **Django contrib module** named `django.contrib.auth`. (already installed by default when you create a project and use `django-admin startproject...`).

## Settings.py 

`django.contrib.auth`, `django.contrib.contenttypes`, `django.contrib.sessions`, `django.contrib.messages` are all very important modules that support authentication in Django. (all exist by default)

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'authApp', # add the name of our application into settings.py
]
```

### Add Support for Static Files

```python
STATIC_URL = 'static/'
STATICFILESDIRS = (
	os.path.join(BASE_DIR, 'static)
)

```

## Creating the User Registration - `form.py`

We are going to create a Django form to allow the user to **create an new account and register**.  Refer to [[Django Forms]] for more detail on how to create forms in Django. 

- Add `form.py` into the application directory and import the `forms` module

- **User Model Import**: We need to import the `User` model/class from `django.contrib.auth.models`. 

	- The `User` class allows **users to enter their username and password into the application**. We need this class to allow users to register. 

```python
from django import forms
from django.contrib.auth.models import User

```

## Difference Between `forms.Form` and `forms.ModelForm`

`forms.Form` and `forms.ModelForm` are two base classes for forms in Django that many of the forms we build inherit from. The main difference is in automation and flexibility. 

`forms.Form`: 

- Use this when your goal is to just collect data. Use when you want to build **contact forms, search bars, or password change forms**. 

- With this manual approach, you **define all the fields yourself** and Django handles the validation. You also have to manually create the logic for sending an email or saving the data somewhere. 

- No database link

`forms.ModelForm`: 

- This class looks at a **existing database model and automatically builds the form fields based on that model**. 

- Use when you want to build **registration forms, blog post creation...**. (more suitable for CRUD operations)

- The form will automatically inherit the existing field types, help text, and validation from the model we specify. (This class is strictly tied to a specific model).

>[!note]
>When using `forms.ModelForm`, you arent restricted to just having the class inherit its fields from a specific model. You can create your own custom fields and add it to the class regardless. 

### Why Did we use `forms.Form` for our `ContactForm()`? 

This is because the user was only entering their name and email and message into the form. We **didn't need to save their data anywhere or store it**. Essentially, we didn't have to store their contact info in a database. There was no in between step (we just had to validate the user input and leave it at that). 

### Why Did we use `forms.ModelForm` for our `RegisterForm()`? 

This is because a `User` is now a **record that needs to be stored in a database**. We need to be able to access their username and password information so we can link that information to their account. We now need to save the data somewhere. 

## Creating a Registration Form Class 

This class will be the main **registration form users can use to create a new account and sign up.**  Since we are creating a new form, we need to create a `Form()` class. 

- The class will inherit from the base Django class `Forms.ModelForm`

- We will need two main items: 

	- `password`: Allow the user to create a **new password** for their account.

		- `CharField`: use this method from `forms` because the `password` is a string of characters. 

		- **Add a Widget**: The `password` field is going to have a widget which is going to be `forms.PasswordInput`. We could have used a basic field with no widgets, but that would make the password visible. By using this widget, Django will automatically input the text using dots or stars.

		- The widget also clears the input when the user reloads the page for added security 

	- `password-confirm`: confirmation field for the password the user created. Same as the `password` field but add a label to make sure we know what the field is.

```python
class RegisterForm(forms.ModelForm):
	password = forms.CharField(widget = forms.PasswordInput)
	password_confirm = forms.CharField(widget = forms.PasswordInput, label = 'Confirm Password')
```

### The `Meta` Class - `forms.ModelForm`

When we create a class that inherits from `forms.ModelForm`, we are telling Django that we want this class to inherit from a **specific database model**. But Django does not know which one we are talking about. This is usually a **nested class** within the outer form class. 

**Nested Class in Python**: 

 Helps to separate out tasks between two classes. The forms logic is separated from the forms configuration. 

**Key Roles of `Meta`**: 

- Tells Django which model should be used (who am I representing?)

- Tells Django which fields from that model do we want to show in the form (we can pick and choose, what parts are shown?) using `fields = `

- Creates a link between our outer class and a database table using `model = `

**`Meta` Fields**:

We can define specific fields in this list that tell Django what to **show in the form** (on top of adding custom fields in the outer class if we want widgets). 

- Fields that we overrided in our outer class by adding custom widgets (`password'`) that are included in the `User` model should be included in the `fields`.

- Any other existing fields in `User` should be added to `fields` (`username`, `email`)

In our case, `username` and `password` are already fields that are included in the `User` class but we still need to add them into `fields` so that Django knows we want to show them in the form.

`password_confirm` is not a field included in the `User` class but we still add it to `fields` because we defined in in the outer class. 

```python
class RegisterForm(forms.ModelForm):
	password = forms.CharField(widget = forms.PasswordInput)
	password_confirm = forms.CharField(widget = forms.PasswordInput, label = 'Confirm Password')
	
	class Meta: 
		model = User # the database model that this class should reference is 'User'
		fields = ['username', 'password', 'password_confirm'] 
```

### Adding Validation - `clean()` Function in `RegisterForm()`

**Why Add Manual Validation Logic?**

We need to add validation to our class because `password_confirm` is not a **built-in model field for `User`**. 

- Django cannot automatically check if the text entered in `password_confirm` matches the text entered for `password`.

`def clean(self)` is implemented to ensure that certain field conditions are met **beyond basic validation provided by Django** (runs after default validation is done by Django). Does any form-wide cleaning after `.clean()` from `ModelForm()` has been run on every field. 

- We use `clean(self)` to enforce rules such as how `password` and `password_confirm` should match. 

- `cleaned_data = super().clean`: `cleaned_data` will call the **parent classes `clean()` method**. `super()` is the parent class which is the `ModelForm()` class. `cleaned_data` Stores all the validated fields.

	- This will run **base cleaning and validation provided by Django forms ON ALL FIELDS**. Before we can do any extra validation and check if the two passwords match, **we must pass this initial validation first**.

	- The `clean(self)` method runs after basic validation. In this way, we ensure that we are working with data that has already gone through an initial pass.

- `password = cleaned_data.get('password')`:  fetch the password entered by the user **after basic validation is done**. 

- `password_confirm = cleaned_data.get('password_confirm')`: fetch the confirmed password the user entered **after basic validation is done**. 

**Check if the passwords match**

if `password` and `password_confirm` are valid values and they do not match, then **Raise a validation error (`forms.ValidationError('message')`). 

Otherwise, everything checks out and the values of `password` and `password_confirm` match so we can just return the validated values.

```python
if password and password_confirm and password != password_confirm: 
	raise forms.ValidationError("Passwords do not match")
```

### Final `RegisterForm()` Code

```python
class RegisterForm(forms.ModelForm):
	password = forms.CharField(widget = forms.PasswordInput)
	password_confirm = forms.CharField(widget = forms.PasswordInput, label = 'Confirm Password')
	
	class Meta: 
		model = User # the database model that this class should reference is 'User'
		fields = ['username', 'password', 'password_confirm'] # fields to include in our form
	
	def clean(self): 
		cleaned_data = super().clean() # inherit clean() from the parent (ModelForm)
		password = cleaned_data.get('password')
		password_confirm = cleaned_data.get('password_confirm')
		if password and password_confirm and password != password_confirm: 
			raise forms.ValidationError("Passwords do not match")
		
		return cleaned_data
		

```

## Adding View Functions to Handle User Registration - `views.py`

### Imports

Import `redirect` to ensure that the user is redirected to the correct page once a form is valid and correct. 

```python
from django.shortcuts import render, redirect 
```

Also import the following modules from `django.contrib.auth`: 

```python
from django.contrib.auth import authenticate, login, logout
```

### Decorator and Mixin Imports

Also import the following **decorator** from `django.contrib.auth`: 

```python
from django.contrib.auth.decorators import login_required
```

- Used to ensure that a user is **logged in** before they can **access a specific view function**

Also import the following **mixin** from `django.contrib.auth.mixins` for class-based views:  

```python
from django.contrib.auth.mixins import LoginRequiredMixin
```

- Used with **class-based views** to restrict access to certain templates to only authenticated users. (verifies that the current user is authenticated).

- **Our class-based view would inherit from this mixin in its definition**

### Decorators in Python - Function Based Views

Decorators in Python are used to modify or extend the behaviour of functions or methods **without changing the original source code**. They are functions that take in another function as argument, add functionality, and return a new *decorated function*

- Commonly used in **authentication or access control to add functionality**, we will be using the `login_required` decorator 

#### Decorator Use Case

- We might use this decorator to ensure that if a user ls logged in, they can access a specific HTML template or view when they enter a `HttpRequest`. If they are unauthenticated, they will be **redirected to the login page**

```python
from django.contrib.auth.decorators import login_required
from django.shortcuts import render

@login_required # use the decorator above the view definition
def my_view(request):
    # This view (html template) can only be accessed by logged-in users
    return render(request, 'my_template.html')

```

### Mixins in Python - Class Based Views

Mixins in Python are **reusable classes** that can add specific functionality to **class-based views**. Mixins themselves are classes that give other classes more functionality and might be used to modify their behaviour without much complexion.

- **Class-Based Views (CBV)**: Views that are classes 

- **Function-Based Views (FBV)**: Views that are functions

>[!note]
>Views in Django can either be classes or functions

### When Do You Typically Use CBV or FBV?

**When to use FBVs**: 

- Creating a single function or a simple redirect to a home page 
- Not a very standard CRUD operation
- When implementing reusable behaviour with decorators

**When to use CBVs**: 

- Creating a class with methods that do more than just a simple redirect
- More standard for CRUD operations
- When implementing reusable behaviour with Mixins

### `View` and `User` Imports

Also import the following from `django.view` for class-based views: 

```python
from django.views import View
```

- Imports the base `View` class from `django.views`. This is the base view class that acts as the fundamental building block for all other **class based views**. 

Also import the following from `django.contrib.auth.models`:

```python
from django.contrib.auth.models import User #import user model/class
```

Also import the `RegisterForm()` class from `form.py`: 

```python
from .form import RegisterForm #import the RegisterForm() class we created in form.py
```

## Creating Different View Functions 

**Most commonly,** each HTML template we want to render will be associated with its own view function we define in `views.py`.  

We will create the following 4 different view functions: 

- `register_view(request)`: Handle the registration logic so that new users can register. Also needed since we created a `RegisterForm()` form. 

- `login_view(request)`: Handle the login logic so that once users are registered, they can login. 

- `logout_view(request)`: Handle the logout logic so that users can logout of their accounts. 

- `home_view(request)`: The home page logic. 

	- Use the `login_required` decorator for this view function as users can only access the home page if they are logged in. 

### `register_view(request)`

```python
# Defines the register view function to handle the registration form 
def register_view(request):
	if request.method == 'POST':
		form = RegisterForm(request.POST)
		if form.is_valid(): 
			username = form.cleaned_data.get('username')
			password = form.cleaned_data.get('password')
			# create the new user 
			user = User.objects.create_user(username = username, password = password)
			# allow the user to login immediately without redirecting them 
			login(request, user)
			# after logging redirect the user to the home page
			return redirect('home')
	else: 
		form = RegisterForm() # create an empty registration form 
		return render(request, 'accounts/register.html', {'form': form})
	
```

#### Checking if the Request Method is `POST`

First, we need to check if the `request.method` is `POST` or `GET` as this determines if the user has actually **submitted and filled out data or not**. 

- If it is `POST`, then the user has **entered their information** and submitted it to the webserver. In this case, instantiate a form `form = RegisterForm()` object with the filled in data (`request.POST`). 

#### Checking if the Registration Form is Valid

If the form is valid, then access the cleaned `username` and `password` values. `is_valid()` calls the internal `full_clean()` function which runs multiple validation rules in order. After base cleaning is done by Django, our `clean()` method in `form.py` will run. 

Therefore, after **all validation has passed**, `form.cleaned_data` will be populated with the validated data. We access this cleaned data from `form.cleaned_data` which is not directly related to the `clean()` function in `form.py`.

- `cleaned_data` contains the cleaned `username` and `password` values. 

```python
if form.is_valid(): 
	username = form.cleaned_data.get('username')
	password = form.cleaned_data.get('password')
```

**Flowchart**:
`
```code
form.is_valid() // initial check runs
    ↓
full_clean() // internal cleaning from Django
    ↓
Field validators // internal cleaning from Django
	↓
clean_fieldname() methods  // internal cleaning from Django
	↓
clean(self) // in form.py
    ↓
If all pass → form.cleaned_data is populated
    ↓
You access via form.cleaned_data.get(data)
```

#### Create A New User 

Because this is the register view, once we have access to the `username` and `password` the user enters into the registration form, we can then officially create that new user with their details. We will make use of the built-in `User` class. 

- `User.objects.create_user`: `create_user()` is a helper function in the `User` class that we can use. This creates a new user based on the `username` and `password` that we accessed via `cleaned_data`. 

```python
if form.is_valid(): 
	username = form.cleaned_data.get('username')
	password = form.cleaned_data.get('password')
	# create the new user 
	user = User.objects.create_user(username = username, password = password)
```

#### Allow the User to Login (Immediately)

As part of the registration, we allow the user to login immediately **without having to be redirected to a separate login page**. 

> [!warning]
> Without allowing the user to login, we would first have to redirect them to a login page, they would then re-enter all their credentials, and then they would be able to access the home page. **This is bad user experience**. 

`login(request, user)`: This method takes in the `HttpRequest` (which is a `POST`) request and the `user` we created. 

- `login()` **creates a new session for the authenticated user** and it marks the created user as authenticated in the `POST` request. 

```python
if form.is_valid(): 
	username = form.cleaned_data.get('username')
	password = form.cleaned_data.get('password')
	# create the new user 
	user = User.objects.create_user(username = username, password = password)
	# allow the user to login immediately without redirecting them 
	login(request, user)
	# after logging redirect the user to the home page
	return redirect('home')
```

#### Alternate Case - If the `HttpRequest` is `GET`

If the `request` is `GET`, then the user **has not entered any information** and are viewing an **empty registration form**. 

- We do not have any data to send to the webserver and we do not have to create a new user based on the info they entered. 

- In this case, we create an empty `RegisterForm()` object and we render the `register.html` HTML page to the user so they see a registration form that they can fill in.  (pass the URL to `render()`)

```python
else: 
	form = RegisterForm() # create an empty registration form 
	return render(request, 'accounts/register.html', {'form': form})
```

### `login_view(request)`

**Main Difference Between `login_view()` and `register_view()`**

- `register_view()` is used to **create new users** and log them in once they have created an account. 

- `login_view()` is used to **authenticate existing users** and log them in once their credentials have been authenticated. 

| Action                             | `login_view(request)`     | `register_view(request)` |     |
| ---------------------------------- | ------------------------- | ------------------------ | --- |
| **Authenticates** user credentials | Yes                       | No (creates new user)    |     |
| **Creates** user account           | No                        | Yes                      |     |
| **Uses `login()`**                 | Yes (after auth)          | Yes (after creation)     |     |
| **Purpose**                        | Existing users enter site | New users create account | ``` |

#### Checking if the Request Method is `POST`

If the request method is `POST`, then the user has **submitted their credentials** and sent the data to the server. Since their is no saperate login form we created, in this case we just **authenticate the users details**. 

- We need to be able to access the `username` and `password` so that we can authenticate this information later on. 

- `username` and `password` are stored items in the webserver that we can access using `request.POST.get()`.

```python
def login_view(request): 
	if request.method == 'POST':
		username = request.POST.get('username') # acess the username
		password = request.POST.get('password') # access the password
```

