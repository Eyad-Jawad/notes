To do a migration in `SQLAlchemy` we'd use `Alembic`:

```Bash

uv add alembic
uv run alembic init -t async migrations-dir-name

```

In here, `-t` stands for template, combiened with `async` it means use the async template. 
`migrations-dir-name` is the directory name where the migrations will live, it's usually called `alembic`.

You also need to remove `engine.base.create_all`, or `Base.metadata.create_all`.

After this you need to do two things, there willl be a variable called `sqlalchemy.url` in one of the files `alembic` created, an `.ini` one, remove it's value to be:

```ini

# Old
sqlalchemy.url = driver://user:pass@localhost/dbname 

# New
sqlalchemy.url = 

```

Then configure `alembic/env.py` to get the database url from `.env` or anything, by writing this:

```Python

config.set_main_option("sqlalchemy.url", YOUR_DB_URL)

```

Know that you must import `Base`, and models to the file. 

Change `target_metadata` to equal `Base.metadata`.

Then you can do what is equivalent to commits:

```Bash

uv run alembic revision --autogenerate -m "Some db changes message"

```
