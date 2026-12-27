## What are Serializers?

Serializers allow complex data (querysets and model instances to be converted into **native Python datatypes** that can then be rendered into content types such as `JSON` or `XML`.

**Deserialization**: A process that takes parsed data and converts it back into the complex data types such as models and querysets (done after validating the data)

- Serialiazers allow us to convert our Django models or querysets into `JSON` data. This is an essential step for implementing our **API endpoints** dependant on the models we created for our client. 

- Deserialization allows us to take that `JSON` data and convert it back into the complex data types 

Serializers work similarly to the `form` and `ModelForm` classes in base Django. 

## Why Serialize?

The backend of our application and the frontend of our application speak different languages. In order for them to communicate, we need a formal way for them to understand each other .

### 1.) Cross-Language Communication

**In Our Backend**: We have Django models that are built using complex Python objects. 

**In Our Frontend**: We are likely using tools like `ReactNative` and `Javascript` but the frontend has no idea about the structure of our backend (it does not know what a `Category` object or what a `Task` object is).

**Why JSON?**: JSON is the universal text format of any web application. We can convert our Python objects into JSON so that our frontend application can easily read and use our data. 

### 2.) `HTTP` Only Understand Text Data

Suppose a client makes a `GET` request to our API, the response will be sent to the client over the internet via `HTTP`.

**`HTTP` cannot transmit complex Python objects like models or database rows as the response**. `HTTP` can only transmit text data or raw byte data. 

Therefore, Serialization helps to translate our complex database objects into a simple text format like JSON that can easily be sent over the network. 

### 3.) Validation and Security 

**Deserialization** handles data coming in. For any incoming requests: 

- The frontend will send a JSON string. 

- The serializer will process that JSON data, check if the data is valid and converts the data back into a python object

- **After the data passes the serializers validation**, Django will save it to the database. In this way, our database is protected from incorrect or malicious data. 

## `Serializer` and `ModelSerializer` Classes

Django REST Framework provides these two classes as a way to control the output of responses. 

- `ModelSerializer` provides a quick way of creating serializers that deal with model instances and querysets. 

Creating a serializer is very similar to declaring a Django form. 

### Example 

In this example shown on the docs, a serializer is declared to serialize and deserialize data that corresponds to `Comment` objects.  This `CommentSerializer` inherits from the base `Serializer` provided by `rest_framework. 

- Suppose with this object, we want to get a list of comments. This serializer with the fields we defined will determine what fields are present in the response. These fields will be converted from Python data types into JSON data. 

```python
from rest_framework import serializers

class CommentSerializer(serializers.Serializer):
	## add fields to your serializer that determine the output of the response 
	email = serializers.EmailField()
	content = serializers.CharField(max_length = 200)
	created = serializers.DateTimeField()
```

## Creating `Serializers.py`

This file is where we will create serializers for our `Category` and `Task` models.

- Import the required module `serializers` and import the models for which we want to create serializers for: `Category` and `Task`

```python
from rest_framework import serializers
from .models import Category, Task
```

## Serializers for the Category Model

###  BaseCategorySerializer`

We now want to create a Python class that will be the serializer for one of our models in `models.py`, the `BaseCategorySerializer`.

This class will inherit from and extend the base functionality of the `ModelSerializer` class from `serializers`.  We are inheriting from `ModelSerializer` because we are creating a serializer for a specific model. 

Inside this class, we need to create an **inner `Meta` class** for metadata that will lay out all the fields from the `Category` model that we **want to be converted into JSON data (serialized)**. 

- This is very similar to how we created Django forms before. (an inner class is used to differentiate the outer classes actual logic and the inner classes configuration)

- The `Meta` class will link the serializer to a specific Django model. Therefore, we need the `Meta` class and the `model` field inside it to specify which Django model we are using. (`DRF` which is a routing framework needs to know that this serializer should point to a specific django model).

**Meta will control which fields are exposed to the API** 

- We can control which fields of our models are read or written or allowed to be in JSON format. 

- You might also have some `read_only_fields` as well. These fields will be ignored by the DRF when a `PUT` or `POST` request is sent from the server. 

	- `read_only_fields`: if a field is `read_only`, they will be **included in the API output, so in the response of a request** but they wont be included in the input during CRUD operations. 

**How do we tell which fields to serialize and which are read only?**

Imagine we want a response that tells us a list of all the tasks or categories the user has created in their profile, we would want to serialize those fields that tell the user useful information about the tasks/categories. 

- Since the `user` is automatically set by the backend, we want to ensure `user` is a `read_only` field. This means cannot manually create or update their information unless they have admin capabilities. 

So in the code below, we want the `name` and `color_hex` fields of the `Category` model to be serialized and converted into JSON data. 

```python
class BaseCategorySerializer(serializers.ModelSerializer):
	class Meta: # pyrefly: ignore
		model = Category
		fields = [
			'name', 
			'color_hex'
		]
		read_only_fields = [
			'user'
		]
```

## Serializer Fields - How do they Work? 

The `ModelSerializer` will look at the `Category` model, and will look at the types of the fields we created in `models.py`. We dont have to specify which serializer field to us for each of the fields in our serializer as it can handle that itself by looking at the model. 

- Fields handle conversion between primitive values and internal data types. The fields in the serializer also deal with validating input values and setting the values from the parent objects. 

## CategoryManager and CategoryQuerySet and Custom Methods

In our serializer class, we can add custom methods that allow the user to for example create a category or task in a `POST` request. 

**However**, since our `CategoryManager` class already has a method that creates a new category, we dont need to override that method in our serializer class. If we do, it would be extra code. 

When a `POST` request is made such as `**POST /api/categories/**`, the `ModelSerializer` is already smart enough to create objects automatically, so the DRF will call our `create()` function we created in our `models.py` under the `CategoryManager` which we can access using: 

- `Category.objects.create_new_category(**validated_data`) where `validated_data` is valid data from the user.

>[!note]
>refer to [[Django Model Managers]]  and [[Django Model QuerySets]] for more information on the reasoning and implementation of these classes. 

### Custom Validation Methods in Our BaseCategory Serializer

We can also add methods in our serializer to validate information.

However, since the color hex codes are automatically validated by `Djangorecurrence` and the name of the category has no restrictions other than a max length, we dont need to add custom validation methods to the base category serializer.





