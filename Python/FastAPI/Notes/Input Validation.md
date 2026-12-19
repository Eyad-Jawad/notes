There are two type of validation in `FastAPI`, at least as far as I'm aware of, the first one is `typed validation`:

```Python

@app.get("/route/{params}")
def func(params: int):
	return 1

```

`params` must be an `int` here, by the way, you needn't write the route as `f"/route/{params}"`, there's no need for the `f`

The other one is `Pydantic Models`, more on tzhem here: 

## Validation Exceptions

Validation errors are different from `HTTPException`, that's because one is handled by `FastAPI`, and the other is handled by `Starletter`.

you can find how to implement handlers for them [[Raise Errors With The Appropriate Interface#Validation Exception|here]]
