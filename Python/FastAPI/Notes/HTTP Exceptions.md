You can raise HTTP exceptions in case of en error for the client to see using `FastAPI`'s `HTTPException`:

```Python

from fastapi import HTTPExcpetion, status

@app.get("/route")
def func():
	if x == 0:
		raise HTTPException(
			status_code=status.HTTP_404_NOT_FOUND,
			detail="Some error",
		)
	
	return 1

```

We also import `status` to avoid hard-coding error values, but to build an error handler that handles `HTTPExceptions` (which are different from [[Input Validation#Validation Exceptions|Input Validation Exceptions]]), we need to go one level deeper, because this kind of exception is handled by `Starelette` which `FastAPI` is built on, referr [[Raise Errors With The Appropriate Interface#HTTP Exception|here]]

