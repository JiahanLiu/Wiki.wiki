#Install Petalinux 2017.4 on Local Machine for EE382N-4

I did this on Ubuntu 18.04 but the official supported version Ubuntu 16.04. I will detail the bug fixes to get Petalinux to work on Ubuntu 18.04.

You will need sudo access. Throughout the process, you have to make sure the petalinux installer and petalinux processes have access to your installation directory and petalinux files. **You will need chmod all relevant files described below to 700 and chown to your user.** This guide will assume you have the correct chmod and chown settings for the files are you download/create them. 

I had a local ubuntu machine, but you can get a free Ubuntu machine from:
* Google Cloud Platforms's free tier compute engine.
* Install virtualbox for a Ubuntu virtual machine.
* Duo-boot Ubuntu

## Download the installers

From the [xilinx archive download site](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/archive.html), you want to download to download the ```Petalinux 2017.4 Installer``` and ```ZED BSP``` under the ```2017.4``` tab. 

Download or move them to your ubuntu machine. 

#



