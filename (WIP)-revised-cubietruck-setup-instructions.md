1. Download image
1. Burn image
1. Boot image
1. Log in as `root` with the password `x2go`
1. `passwd`  # Change the root password!
1. `mkdir -p /usr/local/tunapanda`
1. git clone -b usernamenumber/ubercubie https://github.com/tunapanda/provision
  * Once this has been tested more I'll merge it into the default branch, but for now the `-b usernamenumber/ubercubie` is required!
1. `cd provision`
1. `cp localconfig.yml.sample localconfig.yml`
1. Edit that file, set site and instance names
1. `pip install 'ansible>1.6'
  * Some versions of Ubuntu come with a broken version of Ansible. :(
1. `scripts/bootstrap.sh`
1. `reboot`  
  * Really shouldn't need to do this, but it seems to address some issues with things not coming up after the very first provisioning. 

Once the cubie comes back up, you should see a wireless access point called `x2go`. If you connect to it, you will now be able to access the device at IP `10.0.0.1` or hostname `$instance.$site.x2go.co`, based on the settings you put in `localconfig.yml`. 