## Install

- `git clone https://github.com/leoauri/moodle-docker` or via SSH
- `cd moodle-docker`
- `git clone https://github.com/leoauri/street-college-moodle-core moodle` or via SSH
- `cp .env-dist .env`
- Setup environment variables:  
`vi .env`
- `cd moodle`
- Load plugins from submodules:  
  - `git submodule init`
  - `git submodule update`
- run `bin/moodle-docker-compose up -d` to start the docker environment.

Visit the front-facing site to trigger Moodle's database init, etc.

## Restore from a backup

Run `bin/moodle-restore path/to/backup`.
The directory provided should contain a pgsql dump named db_backup.sql and a moodledata directory.  

## Update

pass

## Run tests

### Acceptance tests

`bin/moodle-docker-compose exec webserver php admin/tool/behat/cli/init.php` to initialise behat environment.

`bin/moodle-docker-compose exec webserver php admin/tool/behat/cli/run.php --tags=@street_college` runs all tests for [street-college-moodle-core](https://github.com/leoauri/street-college-moodle-core) codebase.  

## Stop

Use `bin/moodle-docker-compose stop` to stop the environment and `bin/moodle-docker-compose down` to pull it down (destroy data).

Use `bin/moodle-docker-compose up -d --build` to rebuild the webserver if you are making changes to the docker machine.  