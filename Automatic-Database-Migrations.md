Historically, keeping your database in sync with what's expected by the code has been error-prone and annoying, but now CATMAID has a simple system for automatic migrations.  If the backend detects that the code requires updates to the database schema, it will apply those automatically.  This page describes what you need to know about these migrations.

## What happened to `master.sql`?

`master.sql` is no longer required, and I've removed it to avoid people thinking that they should make changes to that file.  If you want a dump of the schema of the database please use `scripts/dump-database-schema.sh`.

## I want to make a change the the database

`scripts/add-migration.py`

## I want to switch an existing database to use automatic migrations

`scripts/switch-to-migrations.py`

## I got the error "Migrating the database failed."

This might occur in one of two cases:

* You're adding a new migration yourself.  Something's wrong with your SQL, and you need to check the error in Apache's `error.log` file.
* Or you've just updated the code for an existing installation of CATMAID.  Please see "I want to switch an existing database to use automatic migrations" above.

## How does this affect new installations?

I have updated the INSTALL file in this commit: FIXME - complete this

Now you can choose whether to insert the test projects separately from setting up the schema.