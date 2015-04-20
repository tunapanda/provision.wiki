1. Download image
1. Burn image
1. Boot image
1. Log in as root
1. `mkdir -p /usr/local/tunapanda`
1. git clone -b usernamenumber/ubercubie https://github.com/tunapanda/provision
1. `cd provision`
1. `cp localconfig.yml.sample localconfig.yml`
1. Edit that file, set site and instance names
1. `pip install 'ansible>1.6' # some versions of Ubuntu come with a broken version of Ansible. :(
1. `scripts/bootstrap.sh`