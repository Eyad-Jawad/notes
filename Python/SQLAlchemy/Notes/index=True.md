This is an argument you can pass so the database creates a table for index for the given column so it makes quries potentialy much much faster, in case of strings at least:

```Python

class Table(Base):
	.
	.
	.
	username: Mapped[str] = mapped_column(index=True)

```