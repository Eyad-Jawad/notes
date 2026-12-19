A `Pydantic` model is built-in `FastAPI`, and has a lot of validation options this is how it basically looks:

```Python

from pydantic import BaseModel


class Item(BaseModel):
	name: str
	price: int

```

You can also enforce length constraints:

```Python

from pydantic import BaseModel, Field


class Item(BaseModel):
	name: str = Field(min_length=2, max_length=30)
	price: int

```

As of now, this is a dictionary, which can be accessed using brackets, if you want to access it's attributes as an object you can do:

```Python

from pydantic import ConfigDict

class Item(BaseModel):
	model_config = ConfigDict(from_attributes=True)

```

Now you can validate [[SQLAlchemy Table|SQLAlchemy]]'s models as well using pydantic and running:

```Python

response = Item.model_validate(item)

```

To use a `Pydantic` model for validation in `FastAPI` you can do:

```Python

@app.post("/path")
def func(item: Item):
	return 1

```

Now, if a request is sent with, say, a name being an `int` instead of a `str`, an exception will be raised, or if the `name` is shorter than `2` characters, or if an attribute is missing, and etc.

You can also enforce the models to the responses:

```Python

@app.get("path/{post_id}", response_model=Item)
def func(post_id: int):
	return {
		"name": "something",
		"price": 33
	}

```

You also can validate nested models:

```Python

class Something(BaseModel):
	user: User

```

And this user can use the `ConfigDict` above to inherit from [[SQLAlchemy Table|SQLAlchemy Models]] as well, and do some complex nested things.

And with that, you can return an `SQLAlchemy` orm object, and the `Pydantic` `response_model=` will handle the transformation to `JSON`.