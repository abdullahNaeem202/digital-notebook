## Testing Both Our Models - Category and Tasks

### Imports

```python
import pytest
from django.contrib.auth import get_user_model
from django.core.exceptions import ValidationError
from .models import Category, Task
from typing import Any
```

- `import pytest` --> import the `pytest` module in Python once installed to test each of our models. 

#### `from django.contrib.auth import get_user_model`

  imports the `get_user_model()` function from `django.contrib.auth`

- if we defined `AUTH_USER_MODEL` as a custom user model that does not use the default `User` class in Django, then we might want to retrieve the custom user model. 

	- We defined a **custom User model** in `settings.py` as `users.User` which is the custom `User` model in the `users` backend. 

```python
# Custom user model
AUTH_USER_MODEL = "users.User"
```

- by using `get_user_model()`, we can directly retrieve our custom user model from the other backend source by simply defining a global `User`in our `models.py`

```python
# access the User model first
User = get_user_model()
```

- call this function when you want to query a database for users or access specific users (once the custom `User` model has been extracted)

```python
# how to query users

User = get_user_model()

# Now you can use 'User' exactly like a normal Django model (table)
all_users = User.objects.all() 
admin_user = User.objects.get(username='admin')
```

#### `from django.core.exceptions import ValidationError`

Use this import when creating tests

- When data entered by the user fails to meet the criteria of a Django form, then raise this error. 

- Typical use cases are within a models `clean()` method to enforce custom logic 

```python
raise ValidationError('Invalid Email')
```

#### `from .models import Category, Task`

Imports the `Category` and `Task` models that we have created in `models.py` into our testing file

#### `from Typing import Any`

Imports the `Any` **special type** from Pythons `Typing` module. This is a static type that is compatible with every other type. 

- When you declare a Python variable as type `Any`, then any type checker (like `PyreFly`) will allow any operation on it and will not report errors for method calls or access to attributes. 

- **Every type is compatible with `Any`, and `Any` is compatible with every type**.

In the example below, `item` is an input to the function `process_data()` with type `Any`.  The function returns no value. Any type checker built in to this program will allow any operation to be done on `item` (checker is disabled on `item`)

```python
from typing import Any

def process_data(item: Any) -> None:
    # The type checker will allow any operation on 'item'
    print(item)
    if hasattr(item, 'execute'): # checks if `item` has an method `execute`
        item.execute()

# These are all valid according to type checkers (no errors)
process_data(10)
process_data("Hello")
process_data([1, 2, 3])
```

>[!note]
> In Python, we can explicitly specify the data type of variables, functions, parameters (inputs), and return values with type annotations. Type checking modules like `PyreFly` can be installed to automatically check for correct typing in your code. 
> ```python
> age: int = 25 # defines a variable 'age' with type `int`
> def greet(name: str) --> str: # defines a function greet() with input 'name' of type 'string' that returns a string
> ```

### Testing Fixtures - Creating the Fixture for Test User Data

Defines a fixture called `test_user_data()` which returns a dictionary type that contains two strings. Each key and value pair are string values. 

Returns a dictionary of example user data values. 

- Assign the key `username` to the value `testuser

- Assign the key `email` to the value `testuser@example.com`

- Assign the key `first_name` to the value `Test`

- Assign the key `last_name` to the value `User`

- Assign the key `password` to the value `testpassword`

If we want to define any test function that needs this test data to properly work, we can simply pass the name of our fixture which is `test_user_data()` into that test function and `pytest` will automatically inject all the data we need so we can use it.

```python
@pytest.fixture
def test_user_data() -> dict[str, str]:
    return {
        "username": "testuser",
        "email": "testuser@example.com",
        "first_name": "Test",
        "last_name": "User",
        "password": "testpassword",
    }
```

### Testing Fixtures - Creating the Test User 

If we want to define any test function that needs a test user to work, we can pass the name of our fixture which is `user()` into that test function and `pytest` will automatically pass the created `user` into the test. 

This `user` fixture also takes in several other fixtures as arguments so we can use that data in the setup of our user tests. 

**Arguments**: 

- `db`: a **built-in fixture** in `pytest-django`. It tells Django that this fixture needs access to the database. Since we are dealing with users, we need access to the database. 

	- Having a type of `Any` means that the type checker will accept anything for this argument as its type. 

- `django_user_model`: a **built-in fixture** in `pytest-django`. This fixture dynamically provides the custom User model in our project.

	 - Having a type of `Any` means that the type checker will accept anything for this argument as its type. 

- `test_user_data`: a **fixture** that we created that returns a dictionary containing string key and value pairs of the test user data. 

	- Therefore, the type of this fixture is what it returned earlier. 

- ``-> "User":``: Tells our type checker that this fixture will return an instance of the `User` class.  An instance of a class just means an object created of a class. 

**Return Value**: 

To create a new user, we need to return the `.objects.create_user()` method from the built-in `django_user_model` fixture. We can utilize this fixtures built in method as we added it as an argument into our `user()` fixture. 

- `**test_user_data` is unpacking the content inside of the `test_user_data` dictionary. We can simply use this dictionary and its content inside of our `user()` fixture because we added it as an argument. 

- Now the function call becomes `create_user(username='testuser`, `email='testuser@example.com, ...`

```python
@pytest.fixture
def user(db: Any, django_user_model: Any, test_user_data: dict[str, str]) -> "User":
    return django_user_model.objects.create_user(**test_user_data)
```

### Testing Fixtures - Creating the Test User 

Since we are dealing with creating a category, we need access to the database. 

**Arguments**: 

- `user:"User"`: requests to use the `user()` fixture we created earlier. Therefore, `pytest` will first run the `user()` fixture before it runs the `category()` fixture. So `pytest` will essentially create a brand new user and then pass that created user into this fixture. 

- ``-> "Category":``: Tells our type checker that this fixture will return an instance of the `Category` class.  An instance of a class just means an object created of a class. 

**Function Logic and Return Value**: 

- We are creating a new Category using the `.create()` method 

```python
@pytest.fixture
def category(db: Any, user: "User") -> "Category":
    new_category = Category.create(
        name="Test Category", 
        color_hex="#FFFFFF", 
        user=user)
    return new_category
```