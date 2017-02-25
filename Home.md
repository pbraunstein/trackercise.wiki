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
1. `virtualenv venv`
1. `source venv/bin/activate`
1. `sudo yum install libffi-devel`
1. `sudo yum install nginx`
1. `sudo yum install gcc`
1. `sudo yum install postgresql95-server.x86_64`
1. `sudo yum install postgresql95-devel.x86_64`
1. `pip install six` (This should be moved to requirements probably)
1. `pip install -r requirements.txt`
1. `curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash` // installs nvm
1. `nvm install 6.9.5`
1. Go to static directory
1. `npm install`
1. `npm run build`
1. Replace `nginx.conf` server section with:
    ```
    server {
        location / {
            proxy_pass http://localhost:8000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /static {
            alias /home/ec2-user/trackercise/app/static/dist;
        }
    }
    ```
1. start nginx with `sudo /etc/init.d/nginx`
1. start gunicorn with `gunicorn manage:app`
1. Connection should work via HTTP!
