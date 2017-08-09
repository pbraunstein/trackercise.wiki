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

### Lines of code in the project
* Run `find . -type f -name "*.ts" ! -path "./app/static/node_modules/*" -o -type f -name "*.html" ! -path "./app/static/node_modules/*" -o -type f -name "*.js" ! -path "./app/static/node_modules/*" ! -path "./app/static/dist/*" -o -type f -name "*.json" ! -path "./app/static/node_modules/*" ! -path "./app/static/dist/*" -o -type f -name "*.py" ! -path "./app/static/node_modules/*" -o -type f -name "*.bash" ! -path "./app/static/node_modules/*" | xargs wc -l` from root of project

### Compile front end and run
* Run `npm run build --prefix app/static/ && say "done"  && gunicorn manage:app`

### Testing (all from root of project)
* All tests: `nosetests -v`
* Unit tests: `nosetests -v --exclude-dir=app/service_tests`
* Service tests: `nosetests -v app/service_tests`
* Python code style `flake8 .`

### Deploying
1. Launch an EC2 instance with the appropriate security settings
1. Run `sudo yum update`
1. Run `sudo yum install git-all` to install git
1. Run `git clone https://github.com/pbraunstein/trackercise.git` to clone the repo
1. `cd trackercize`
1. `./aws_setup.bash` to install and build a bunch of things
1. Create RDS instance (should *not* be publicly available)
1. Create a database using the `createdb` psql tool ssh'd from EC2 instance. e.g. `createdb -h [ENDPOINT w/o port number] -p 5432 -U [DATABASE USER NAME] [DB_NAME]` then enter database password
1. In ec2 instance export the `DATABASE_URL` as `postgresql://USER:PASSWORD@DB_ENDPOINT/DB_NAME`
1. `source venv/bin/activate`
1. `python manage.py db upgrade`
1. `python manage.py run_importers`
1. Start the server (see below)

### Starting the gunicorn and nginx server
1. source the virtual environment
1. `./start_prod_server.bash`

### Stopping the gunicorn and nginx server
1. `./stop_prod_server.bash`

### Setting up weekly exports
1. Install a cronjob: `47 11 * * 2 $HOME/trackercise/backup_s3.bash` Runs every Tuesday at 11:47 UTC time.
1. To edit cronjobs run `crontab -e`
