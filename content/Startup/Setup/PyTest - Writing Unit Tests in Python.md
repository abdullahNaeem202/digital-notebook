## Installation

`PyTest` is a module in Python which we can install using `uv`

```bash
uv tool install pytest
pytest --version 
```

## Plugins 

There are several plugins associated with `Pytest`. Some of them are listed below: 

1.) ``pytest-mock``: Provides a `mocker` fixture. Having this plugin allows you to replace real Python objects with mocks that return specific values or record how they were called. 

- Custom wrapper around `unittest.mock`, which is `pytest`'s default mocker. 

- Use it over the standard library for automatic cleanup (mocks will be automatically undone at the end of each test) and to provide enhance tools. 

```bash
uv tool install pytest-mock
pytest-mock --version 
```

2.) `pytest-cov`: Integrates `Coverage.py` into the `pytest` workflow. Useful for tracking which lines of source code are touched during a test run. 

- Gives you a detailed report that highlights to you which lines of source code were missed during testing and which ones were covered. 

```bash
uv tool install pytest-cov
pytest-cov --version 
```

3.) `pytest-django`: Useful for integrating `pytest` with Django applications. Useful for providing a set of tools for testing Django projects. 

```bash
uv tool install pytest-django
pytest-django --version 
```

## Writing Basic Unit Tests

Suppose you have code in a Python file that you want to test. This could be several functions that you want to see if they work properly. This code might be stored in a Python file (`.py`). 

We will also need a separate Python file that will contain our testing code. 

>[!note]
>For every Python (`.py`) file we want to test, we should have a seperate testing file associated with it. So if we wanted to test code in a file called `main.py`, we would create a testing file for it titled `test_main.py`

### Creating A Test

To write a test, we need to import the code we want to test into our testing file and create an **assertion**. 

*Example*: This is what our `main.py` might look like and the function we want to test: 

```python
def get_weather(temp): 
	if temp > 20: 
		return "Hot" 
	else: 
		return "Cold"
```

*Example*: Suppose we are testing a `get_weather()` function inside `main.py`, we will first **import that function in our testing file** as follows in `test_main.py`: 

```python
from main import get_weather

# testing function
def test_get_weather(): 
	assert get_weather(21) == 'Hot' #assert tells us if a condition is T or F

```

- **If the result of the condition is True, then our test case will pass** 

- **If the result of the condition is False, then our test case fails**

### Run Tests

Navigate to the directory that contains the testing file that tests the code we want to test. Run the following command: 

```bash
pytest test_main.py
```

- `pytest` will show us how many test cases ran a nd their result. (`assertionError`) means that the test failed otherwise if our assertion passed, `pytest` would reflect that as well. 

- It also shows you the test function that ran and in which testing file.

## pytest-django `@pytest.mark.django_db`

`@pytest.mark.django_db` is a **Python decorator** that signals to `pytest` that the test function we are creating now needs access to the Django database. 

- We might have already created a `migrations` folder which constructs our Django database before. 

- In order to write tests for functions that need access to the database, we need to add this decorator at the top of the test function. 

	- We need this decorator to query the database during a test.

## pytest `@pytest-fixture`

`@pytest-fixture` is a **Python decorator** that provides a fast and reliable context for our tests. Before we any testing on our code, we might want to create a dummy dataset or sync an environment like a database. All these setup steps can be done with fixtures.

- Fundamental as part of the **Arrange Phase** of tests. 

See [[PyTest - Anatomy of a Test]] for more details. 

Any services created by a fixture is accessed by **test functions through argument**. In other words, when we are writing a test function that needs data from a fixture, we pass in the fixture as an parameter to that test function. 

```python
import pytest

class Fruit:
    def __init__(self, name):
        self.name = name # assign a fruits name (sets state)

    def __eq__(self, other):
        return self.name == other.name # checks if the name of a fruit is the same as the name of another fruit

@pytest.fixture
def my_fruit(): # fixture that returns an 'apple' instance of the 'Fruit' class
    return Fruit("apple")

@pytest.fixture
def fruit_basket(my_fruit): # fixture that uses the other fixture as an argument. Now 'apple' can be used in fruit_basket()
    return [Fruit("banana"), my_fruit] # a list of one new fruit and 'apple'

# a test that checks if my_fruit() is in the basket 
# pytest will automatically inject the fruit list and the apple instance in to this function so we can compare
# pass both fixutres into this function (this is our test function)
def test_my_fruit_in_basket(my_fruit, fruit_basket):
    assert my_fruit in fruit_basket
```








