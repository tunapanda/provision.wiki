Setup may be more convenient (no keyboard/monitor needed), and include the edX LMS and course creation studio (but no pre-installed course) if you follow the ***"(with edX)"*** instructions below. However, they haven't been tested as thoroughly, and the disk image they use might not even work (I don't have access to the hardware I need to test it right now). Follow the ***"(without edX)"*** instructions if you definitely don't need edX, you need to minimize downloads, or the other instructions don't work for you.

# Initial Setup (without edX)
1. Download a pre-built image of Igor Pecovnik's [Cubietruck Ubuntu](https://github.com/igorpecovnik/Cubietruck-Debian/) distro
  * `wget http://mirror.igorpecovnik.com/Cubietruck_Ubuntu_3.5_trusty_3.4.106.zip`
1. Unzip the image and write it to your SD card
  * `unzip Cubietruck_Ubuntu_3.5_trusty_3.4.106.zip Cubietruck_Ubuntu_3.5_trusty_3.4.106.raw`
  * `dd if=Cubietruck_Ubuntu_3.5_trusty_3.4.106.raw of=/dev/sdX`
    * Replace `X` with your device's letter. Run `dmesg` after inserting the card for hints if you're not sure. 
1. Connect your cubie to a wired Internet connection.
1. Boot your cubie from the SD. The initial boot may take a while. It should configure its self to use either VGA or HDMI, whichever is plugged in during the initial boot. 
1. Log in as root with the password `1234`. You will have to change the password after your first login.
1. Continue to the **Provisioning** instructions below. 

# Initial Setup (with edX)
1. Download the x2go initial setup image (which is Igor Pecovnik's [Cubietruck Ubuntu](https://github.com/igorpecovnik/Cubietruck-Debian/) distro, customized by adding edX and some basic x2go WAP setup).
  * `wget http://geekdome.net/x2go/cubietruck_trusty_edx/x2go_edx.img.bz2`
    * This file is hosted on a server in the US. Outside of the US, you may get better performance downloading it 
from Google [here](https://drive.google.com/file/d/0B6qGOy8XCN41SkgxdDVtZVhZQmc/view?usp=sharing).
1. Write the image to your SD card
  * `bzcat x2go_edx.img.bz2 | dd bs=4096 of=/dev/sdX`
    * Replace `X` with your device's letter. Run `dmesg` after inserting the card for hints if you're not sure.
1. If possible, plug your cubietruck's wired ethernet adapter into the network so it can access the Internet for installations later. 
1. Boot the cubietruck from the SD card. 
  * Did it boot successfully? ***Great!*** Please [let me know!](mailto:brad@tunapanda.org) :)
1. The initial boot may take a while. It should configure its self to use either VGA or HDMI, whichever is plugged in during the initial boot, *but* you don't even need video because...
1. When the cubie finishes booting, you should see a wireless access point called `x2go` appear. 
1. Connect to the x2go wifi network. This will not give you access to the Internet, but you can...
1. ssh to `root@10.0.0.1` with the password `x2go`
1. Change the root password!
  * `passwd`  
1. Continue to the **Provisioning** instructions below. 

# Provisioning
1. Install some packages you are going to need
  * `apt-get install -y git`
  * `pip install 'ansible>1.6'`
1. Clone the tunapanda provisioning repo, if it doesn't already exist
  * `mkdir -p /usr/local/tunapanda`
  * `cd /usr/local/tunapanda/`
  * `git clone https://github.com/tunapanda/provision`
  * `cd provision/`
1. Create a custom configuration file
  * `cp localconfig.yml.sample localconfig.yml`
  * Edit `localconfig.yml` and do the following in the `vars:` section
    * Set `provision__site` and `provision__locations`, as described in the comments 
    * If you followed the "without edX" instructions above, set `edx_portal__enabled: false` 
1. Provision your cubietruck!
  * `scripts/bootstrap.sh`

# Not quite finished yet!!
When this completes, you should now be able to access the x2go web portal at IP http://10.0.0.1 or http://$instance.$site.x2go.co, based on the settings you put in `localconfig.yml`. If things don't seem to be working, try rebooting. It shouldn't be required, but I've seen instances where it has helped.

There are a couple of post-setup configuration tasks you should still do:

The provisioning process starts a set of rsync jobs to download the portal module content (wikipedia, etc). If you reboot, this may be interrupted and not start again until midnight, when the next time the cron job that starts the rsyncs runs. You can manually resume the process by running the scripts in `/usr/local/tunapanda/data/datasync_rsync/...` manually (as root).

You can also download the module content as a tarball [here](http://geekdome.net/x2go/cubietruck_trusty_edx/portal_modules.tar.bz2) if you prefer. Expand it into `/usr/local/tunapanda/data/portal_modules/`.

The portal modules use a search service called rsphider. This tool is not the easiest to configure, and takes a long time to index everything, so I made a sqldump of it instead. Just...

1. Download [this archive](http://geekdome.net/x2go/cubietruck_trusty_edx/sphider_plus.sql.bz2) onto the cubie
1. Run `bzcat sphider_plus.sql.bz2 | mysql -u rsphider -p=rsphider sphider_plus`
1. Navigate to http://10.0.0.1, and confirm that the search bars work
1. Delete the archive (if you want)