# Trackercise

## Useful stuff

### Generate a new migration
`python manage.py db migrate`

### Refreshing database to match csv file
* `python manage.py db downgrade base`
* `python manage.py db upgrade`
* `python manage.py run_importers`

### Ticketing miscellany
* Closed + later means it is something I want to do, but further down the road and don't want it in my direct queue
* Closed + anything else means I'm not going to do it

### Lines of code in the project (This is outdated since the advent of TypeScript)
* Run `find -X . -name '*html' -o -name '*py' | xargs wc -l`

### Testing (all from root of project)
* All tests: `nosetests -v`
* Unit tests: `nosetests -v --exclude-dir=app/service_tests`
* Service tests: `nosetests -v app/service_tests`

### Deploying
1. Launch an EC2 instance with the appropriate security settings
1. Run `sudo yum update`
1. Run `sudo yum install git-all` to install git
1. Run `git clone https://github.com/pbraunstein/trackercise.git` to clone the repo
1. `cd trackercize`
1. `./aws_setup.bash` to install and build a bunch of things

### Starting the gunicorn and nginx server
1. source the virtual environment
1. `./start_prod_server.bash`

### Stopping the gunicorn and nginx server
1. `./stop_prod_server.bash`


