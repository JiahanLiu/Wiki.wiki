#Install Petalinux 2017.4 on Local Machine for EE382N-4

I had a local ubuntu machine, but you can get a free Ubuntu machine from:
* Google Cloud Platforms's free tier compute engine.
* Install virtualbox for a Ubuntu virtual machine.
* Duo-boot Ubuntu

The official instructions are [here](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_3/ug1144-petalinux-tools-reference-guide.pdf). This guide documents all the steps I followed and search stackoverflow for. 
I did this on Ubuntu 18.04 but the official supported version Ubuntu 16.04. I will detail the bug fixes to get Petalinux to work on Ubuntu 18.04.

You will need sudo access. Throughout the process, you have to make sure the petalinux installer and petalinux processes have access to your installation directory and petalinux files. **You will need chmod all relevant files described below to 700 and chown to your user.** This guide assumes you will make the correct chmod and chown settings for the files as you follow the guide or troubleshoot incorrect file permissions yourself.  

## Download the installers

Create a free Xilinx account, and from the [xilinx archive download site](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/archive.html), download the ```Petalinux 2017.4 Installer``` and ```ZED BSP``` under the ```2017.4``` tab. 

Download or move them to your ubuntu machine. 

# Install the dependencies

| Syntax      | Description |
| ----------- | ----------- |
| aaaa      | aaaa       |
| aaaa   | aaa        |
| aaaa   | aaa        |
| aaaa   | aaa        |
| aaaa   | aaa        |

