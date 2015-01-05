*** NOTE: Some of this describes how deployment *should* work in the future, not how it currently works. Many of the links do not go to the master branch/repo, since much of this work has not yet been checked in. Once everything is in place the links will be updated and these instructions will probably go to the main README ***

# Deployment 

## Overview 
There are four ways in which the provisioning system might be used:
blah blah

## Deploying to a vagrant VM:

1. `git clone --recursive -b lng https://github.com/usernamenumber/provision`
1. `cd provision`
1. `vagrant up`

## Deploying to a cubietruck
edX requires several modifications to work on ARM. Thanks mainly to the hard work of Arturo Samanez, we have a prebuilt image of Lubuntu 13 with edX pre-installed.  You will need to begin by using it to create an SD card from which to boot the cubie. 

*Note: these instructions require a Linux machine with a micro SD reader.*

1. Determine the device name of your SD card (e.g. `/dev/sdb`). Try `fdisk -l` as root.
1. `git clone -b edx_Lubuntu-13 https://github.com/iLearner/x2go.git x2go-arm`
1. `cd x2go-arm`
1. `python execute sd /dev/DEVICE_FROM_STEP_1`
  * This will **destroy** any data on the SD card
1. Boot the cubie from the SD
  * sshd is not installed by default in this image (yes, we should fix that), so you will need to connect it to a keyboard and monitor the first time you use it.
  * It should boot directly to a root prompt
1. `apt-get install -y openssh-server`
1. Follow the "commodity PC" instructions below...

## Deploying to a commodity PC

1. Log in as root (or log in as another user and run `sudo -i`). Just using sudo isn't enough, because the ssh keys Ansible needs are stored in root's homedir. This should be fixed, but it's what we have for now. 
1. `export PROVISION_CORE_REPO="https://github.com/usernamenumber/provision"`
1. `export PROVISION_CORE_VERSION="lng"`
1. `wget -O - https://github.com/usernamenumber/provision/blob/lng/scripts/bootstrap.sh | bash`