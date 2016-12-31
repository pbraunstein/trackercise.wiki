# Trackercise

## Useful stuff

### Generate a new migration
`python manage.py db migrate`

### Refreshing database to match csv file
* `python manage.py db downgrade base`
* `python manage.py db upgrade`
* `python manage.py run_importers`
