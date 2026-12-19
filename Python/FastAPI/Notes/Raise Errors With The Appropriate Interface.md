If we want to raise an error in `FastAPI`, and we have two different interfaces; api, and web ui, we can use such a function:

## HTTP Exception

```Python

from fastapi import Request
from fastapi.responses import JSONResponse
from stareltte.excpetions HTTPException as StarletteHTTPException
# We import it as an alias because fastapi.HTTPException is also imported

@app.exception_handler(StarletteHTTPException)
def general_exception_handler(
	request: Request, 
	exception: StarletteHTTPException
):
	message = (
		exception.detail
		if exception.detail
		else "Something went wrong"
	)
	
	if request.url.path.startswith("/api"):
		return JSONResponse(
			status_code=exception.status_code,
			content={"detail": message},
		)
	
	return templates.TemplateResponse(  # A jinja template
		request,
		"file.html",
		{"args": args},
		status_code=exception.status_code,
	)

```

## Validation Exception

```Python

from fastapi import Request, status
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError


@app.exception_handler(RequestValidationError)
def validation_exception_handler(
	request: Request, 
	exception: RequestValidationError
):
	if request.url.path.startswith("/api"):
		return JSONResponse(
			status_code=status.HTTP_422_UNPROCESSABLE_CONTENT,
			content={"detail": exception.errors()},
		)
	
	return templates.TemplateResponse(  # A jinja template
		request,
		"file.html",
		{"args": args},
		status_code=status.HTTP_422_UNPROCESSABLE_CONTENT,
	)
	
```

Two things here, first we return an error of `HTTP_422_UNPROCESSABLE_CONTENT`, that's becasue this is what validation exception is, another thing is that on the api interface the error message is `exception.errors()`, and that is because a validation error with `FastAPI` can be more complex than one string:

```Bash

curl -X 'GET' \
	'http://127.0.0.1:8000/api/posts/adad' \
	-H 'accept: application/json'

{
	"detail":[
		{
			"type":"int_parsing",
			"loc":["path","post_id"],
			"msg":"Input should be a valid integer, 
			unable to parse string as an integer",
			"input":"adad"
		}
	]
}

```