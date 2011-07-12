FIXME: complete this page


## I want to make a change the the database

`scripts/add-migration.py`

## I want to switch an existing database to use automatic migrations

`scripts/switch-to-migrations.py`

## I got the error "Migrating the database failed."

This might occur in one of two cases:

* You're adding a new migration yourself.  Something's wrong with your SQL, and you need to check the error in Apache's `error.log` file.
* Or you've just updated the code for an existing installation of CATMAID.  Please see "I want to switch an existing database to use automatic migrations" above.