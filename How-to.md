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
