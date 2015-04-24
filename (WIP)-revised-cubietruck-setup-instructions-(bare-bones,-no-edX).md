**Note:**  Setup will be a bit more convenient, and include the edX LMS and course creation studio (but no pre-installed course) if you follow [these instructions](https://github.com/tunapanda/provision/wiki/(WIP)-revised-cubietruck-setup-instructions) instead, but they haven't been tested as thoroughly as the ones below. Use these if you definitely don't need edX, or the other instructions don't work for you. 

1. Download a pre-built image of Igor Pecovnik's excellent [Cubietruck Ubuntu](https://github.com/igorpecovnik/Cubietruck-Debian/) distro
  * `wget http://mirror.igorpecovnik.com/Cubietruck_Ubuntu_3.5_trusty_3.4.106.zip`
1. Unzip the image and write it to your SD card
  * `unzip Cubietruck_Ubuntu_3.5_trusty_3.4.106.zip Cubietruck_Ubuntu_3.5_trusty_3.4.106.raw`
  * `dd if=Cubietruck_Ubuntu_3.5_trusty_3.4.106.raw of=/dev/sdX`
    * Replace `X` with your device's letter. Run `dmesg` after inserting the card for hints if you're not sure. 
1. Connect your cubie to a wired Internet connection.
1. Boot your cubie from the SD. The initial boot may take a while. It should configure its self to use either VGA or HDMI, whichever is plugged in during the initial boot. 
1. Log in as root with the password `1234`. You will have to change the password after your first login.
1. Install some packages you are going to need
  * `apt-get install -y git`
  * `pip install 'ansible>1.6'`
1. Clone the tunapanda provisioning repo
  * `mkdir -p /usr/local/tunapanda`
  * cd /usr/loca/tunapanda/
  * `git clone https://github.com/tunapanda/provision`
  * cd provision/
1. Create a custom configuration file
  * cp localconfig.yml.sample localconfig.yml
  * Edit `localconfig.yml` and do the following in the `vars:` section
    * Set `provision__site` and `provision__locations`, as described in the comments 
    * Set `edx_portal__enabled: false` 
1. Provision your cubietruck!
  * scripts/bootstrap.sh

When this completes, you should now be able to access the x2go web portal at IP http://10.0.0.1 or http://$instance.$site.x2go.co, based on the settings you put in localconfig.yml. If things don't seem to be working, try rebooting. It shouldn't be required, but I've seen instances where it has helped.

**You're not quite done yet!**

There are a couple of post-setup configuration tasks you should still do:

The provisioning process starts a set of rsync jobs to download the portal module content (wikipedia, etc). If you reboot, this may be interrupted and not start again until midnight, when the next time the cron job that starts the rsyncs runs. You can manually resume the process by running the scripts in `/usr/local/tunapanda/data/datasync_rsync/...` manually (as root).

You can also download the module content as a tarball [here](http://geekdome.net/x2go/cubietruck_trusty_edx/portal_modules.tar.bz2) if you prefer. Expand it into /usr/local/tunapanda/data/portal_modules/.

The portal modules use a search service called rsphider. This tool is not the easiest to configure, and takes a long time to index everything, so I made a sqldump of it instead. Just...

1. Download [this archive](http://geekdome.net/x2go/cubietruck_trusty_edx/sphider_plus.sql.bz2) onto the cubie
1. Run `bzcat sphider_plus.sql.bz2 | mysql -u rsphider -p=rsphider sphider_plus`
1. Navigate to http://10.0.0.1, and confirm that the search bars work
1. Delete the archive (if you want)