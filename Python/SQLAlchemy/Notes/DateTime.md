## Timezone Aware

To make a timezone aware column in `SQLAlchemy` you'd do:

```Python

from datetime import datetime

from sqlalchemy import DateTime

class Table(Base):
	.
	.
	.
	
	some_date: Mapped[datetime] = mapped_column(
		DateTime(timezone=True)
	)

```

## Datetime Default

To set a default datetime that simulates `SQLite`'s `CURRENT_TIMESTAMP` you can use a `lambda` function:

```Python

from datetime import datetime, UTC

# The column from above
some_date: Mapped[datetime] = mapped_column(
	DateTime(timezone=True),
	default=lambda: datetime.now(UTC),
)

```

`UTC` Makes it timezone aware.