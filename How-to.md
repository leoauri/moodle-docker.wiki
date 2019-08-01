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