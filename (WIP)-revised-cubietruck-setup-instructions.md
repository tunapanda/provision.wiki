# Important!
There is a problem that needs to be solved before the instructions below will work. I got everything working on my cubietruck and created a tarball of the filesystem, hoping I could automate the process of applying a bootloader to an SD, partitioning it, and populating the filesystem with that tarball. However, for reasons I have not yet figured out, the result is never bootable, even when I try adapting the [iLearner x2go scripts](https://github.com/iLearner/x2go/tree/edx_Lubuntu-13), which normally create a bootable SD, to use the alternate root-fs tarball. 

Another approach that might work is to build an SD image with [Cubietruck Debian](https://github.com/igorpecovnik/Cubietruck-Debian) (edit build.sh to make it install Trusty instead), mount it, replace the root fs with the contents of the tarball, and then write it to an SD. Unfortunately for some reason, maybe because I'm using cheap micro->regular SD adapters (and sometimes a USB adapter on top of that to make it usable in a Linux VM), it takes my system literally hours to write an image to the SD, so testing is going very, very slowly. 

Anyway, here are some bits and pieces that may help someone sort this out if they can work on it before I am able to again:

* [tarball of everything that should go on the starting filesystem of a machine ready for deployment](http://geekdome.net/x2go/cubietruck_trusty_edx/rootfs.tar.bz2)
* [My attempt at automating the SD-imaging process](https://gist.github.com/usernamenumber/e7de2608545a9482d342) -- Not working, but maybe it will give someone else ideas.
* [Raw SD image generated with Cubietruck Debian (15G)](http://geekdome.net/x2go/cubietruck_trusty_edx/cubietruck_trusty_edx.raw). Doesn't have the latest stuff on it, so the root fs would need to be replaced with the contents of the tarball.

# Steps
1. If possible plug your cubietruck's wired ethernet adapter into the network so it can access the Internet for installations later. 
1. Boot the cubietruck from the x2go initial setup image image
1. Wait about a minute, and you should see a wireless access point called x2go appear. 
1. Connect to the x2go wifi network. This will not give you access to the Internet, but you can...
1. ssh to `root@10.0.0.1` with the password `x2go`
1. `passwd`  
  * Change the root password!
1. `cd /usr/local/tunapanda/provision`
1. `cp localconfig.yml.sample localconfig.yml`
1. Edit that file, set site and instance names
1. `pip install 'ansible>1.6'
  * Some versions of Ubuntu come with a broken version of Ansible. :(
1. `scripts/bootstrap.sh`

When this completes, you should now be able to access the x2go web portal at IP `http://10.0.0.1` or `http://$instance.$site.x2go.co`, based on the settings you put in `localconfig.yml`.  *If things don't seem to be working, try rebooting*. It shouldn't be required, but I've seen instances where it has helped. 

***You're not quite done yet!***

There are a couple of post-setup configuration tasks you should still do:

1. The provisioning process starts a set of rsync jobs to download the portal module content (wikipedia, etc). If you reboot, this may be interrupted and not start again until midnight, when the next time the cron job that starts the rsyncs runs. You can manually resume the process by running the scripts in /usr/local/tunapanda/data/datasync_rsync/... manually (as root).
  * You can also download the module content as a tarball [here](http://geekdome.net/x2go/cubietruck_trusty_edx/portal_modules.tar.bz2) if you prefer. Expand it into `/usr/local/tunapanda/data/portal_modules/`. 
1. The portal modules use a search service called rsphider. This tool is not the easiest to configure, and takes a *long* time to index everything, so I made a sqldump of it instead. Just...
  1. Download [this archive](http://geekdome.net/x2go/cubietruck_trusty_edx/sphider_plus.sql.bz2) onto the cubie. 
  1. Run `bzcat sphider_plus.sql.bz2 | mysql -u rsphider -p=rsphider sphider_plus`
  1. Navigate to `http://10.0.0.1`, and confirm that the search bars work.
  1. Delete the archive (if you want). 


