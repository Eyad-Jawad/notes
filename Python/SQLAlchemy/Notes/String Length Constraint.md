You can put a constraint on lengths of strings like this:

```Python

from sqlalchemy import String

class Table(Base):
	.
	.
	.
	
	some_string: Mapepd[str] = mapped_column(String(10))

```

It means that `some_string` can't exceed 10 characters