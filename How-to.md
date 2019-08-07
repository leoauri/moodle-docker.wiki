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

Visit the front-facing site to trigger Moodle's database init, or use `bin/moodle-docker-compose exec webserver php admin/cli/install_database.php --agree-license --fullname="Docker moodle" --shortname="docker_moodle" --adminpass="admin" --adminemail="admin@e.mail"` to set up for manual testing.

## Restore from a backup

Run `bin/moodle-restore path/to/backup`.
The directory provided should contain a pgsql dump named db_backup.sql and a moodledata directory.  

## Update

pass

## Run tests

### Acceptance tests

`bin/moodle-docker-compose exec webserver php admin/tool/behat/cli/init.php` to initialise behat environment.

`bin/moodle-docker-compose exec webserver php admin/tool/behat/cli/run.php --tags=@street_college` runs all tests for [street-college-moodle-core](https://github.com/leoauri/street-college-moodle-core) codebase.  

### Unit tests

`bin/moodle-docker-compose exec webserver php admin/tool/phpunit/cli/init.php` to initialise phpunit environment.

Unit tests use the non-standard suffix "test.php", so option `--test-suffix='test.php'` has to be included in the test command.  This runs tests from the `theme/street_college/tests` directory:  
`bin/moodle-docker-compose exec webserver vendor/bin/phpunit --test-suffix='test.php' theme/street_college/tests`

Tests for custom Street College code can be run with these commands:  
- `bin/moodle-docker-compose exec webserver vendor/bin/phpunit --test-suffix='test.php' theme/street_college/tests`
- `bin/moodle-docker-compose exec webserver vendor/bin/phpunit --test-suffix='test.php' blocks/course_participants/tests`

## Stop

Use `bin/moodle-docker-compose stop` to stop the environment and `bin/moodle-docker-compose down` to pull it down (destroy data).

Use `bin/moodle-docker-compose up -d --build` to rebuild the webserver if you are making changes to the docker machine.  