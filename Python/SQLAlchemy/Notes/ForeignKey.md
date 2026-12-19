Take this example:

```Python

from sqlalchemy import ForeignKey
from sqlalchemy.orm import Mapped, mapped_column
from db import Base


class Table1(Base):
	__tablename__ = "table1"
	
	id: Mapped[int] = mapped_column(primary_key=True)
	title: Mapped[str] = mapped_column()

class Table2(Base):
	__tablename__ = "table2"
	
	id: Mapped[int] = mapped_column(primary_key=True)
	table1_id: Mapped[int] = mapped_column(
		ForeignKey("table1.id"),
		nullable=False,
	)

```

This is to say that if a row in `Table2` exists, it must have a valid `table1.id`