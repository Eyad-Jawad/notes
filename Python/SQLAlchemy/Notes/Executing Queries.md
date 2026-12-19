To execute a query the "orm" way, is largely the same between [[Synchronous Database]] and [[Asynchronous Database]]:

```Python

from sqlalchemy import select

stmt = select(Item).where(Item.title == "Something")
result = session.execute(stmt)  # await here if it's an async db
item = result.scalars().first()

```

There are many variants to the last line, `scalar` variants return an orm object, while non `scalar` variants return a `Row`, which is a `tuple` like object.

The difference between variants is clear by the name, for example `scalar_one()` expect exactly one result, `scalar_one_or_none()` excpets either one or none, and etc., in case there are, say, two results when you calld `scalar_one()`, an error will be raised.

You also can chain calls in case of `scalar` methods and do something like: `result.scalars().one_or_none()`, you'd also get an orm object.

The avaiable variant:

```Python

.all()
.one()
.one_or_none()
.first()

```

and the same for `scalar`s but `.scalars()` instead of `.all()`.
