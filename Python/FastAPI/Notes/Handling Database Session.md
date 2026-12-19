If you have a function that yield a database session, you can have this pattern:

```Python

from typing import Annotated

from fastapi import Depends
from sqlalchemy.orm import Session  # assuming you use sqlachemy
# from sqlalchemy.ext.asyncion import AsyncSession  # assuming you use async 

@app.get("/path")
def func(
	request, 
	session: Annotated[Session, Depends(get_session)]  # <-- This pattern
):
	# do stuff

```
