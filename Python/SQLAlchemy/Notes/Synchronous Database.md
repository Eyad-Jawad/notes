To connect to a synchronous database you'd write this:

```Python

from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker


engine = create_engine("sqlite://./db.db")
SessionLocal = sessionmaker(bind=engine)

class Base(DeclarativeBase):
	pass

def get_db():
	with SessionLocal() as db:
		yield db

```

This is the most basic form of it, you can add more shenanigans like passing `connect_args={"arg":bool}` to `create_engine`, or passing some arguments to `sessionmaker` to add some features like disabling `autocommit`, or disabling `autoflush`, make `get_db` a context manager and make it commit or close, and etc.

Note: `Base` class inheriting from `DeclarativeBase` is the more modern `2.0` approach as oppossed to the old `1.0` `Base = decalarative_base()` approach.

But this as it is won't work, that is because you need to do one more thing; create the tables:

```Python

import models  # you must import them first

Base.metadata.create_all(bind=engine)

```

You have a lot of choices here, you can do it in the orchastrator file, or create a function for it, and that function can be a context manager, and etc.