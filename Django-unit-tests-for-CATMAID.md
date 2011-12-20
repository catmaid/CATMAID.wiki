## Loading the test fixtures (schema and data) into a new CATMAID database

FIXME: complete

    sudo -u postgres psql < docs/createuser.sql 
    psql -U catmaid_user catmaid_fixture < django/applications/vncbrowser/tables.sql
    psql -U catmaid_user catmaid_fixture < django/applications/vncbrowser/data.sql

## Dumping changes in a CATMAID instance back to the test fixtures

FIXME: change these scripts so they're not hardcoding a database name

Suppose that to create the data for your test, you needed to add a skeleton and a neuron in your CATMAID instance.  You should then dump the database back to the fixture files afterwards:

    cd ~/catmaid
    scripts/dump-database-schema.sh catmaid_fixture > django/applications/vncbrowser/tables.sql
    scripts/dump-database-inserts.sh catmaid_fixture > django/applications/vncbrowser/data.sql

Then run `git diff` to check that the additions to the fixtures make sense.  (It's a good idea to check how these changes to the fixtures affect which tests pass.)

## Test coverage

If you install `coverage.py` (`pip install coverage` in your virtualenv) you can generate test coverage statistics with:

    coverage run ./manage.py test vncbrowser

Then run:

    coverage html

... to generate HTML output in `htmlcov/index.html`

