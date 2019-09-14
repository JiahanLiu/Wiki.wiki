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
| Header      | Title       |
| Paragraph   | Text        |

* python 3.4.0 or 3.5.2 or 3.6.8
* dos2unix 6.0.4
* ip utility, iproute2-ss151103
* GNU Awk 4.1.3, API: 1.1 (GNU MPFR 3.1.4, GNU MP 6.1.0) 
* xorg-server 1.18.4 
* git version 2.7.4  
* GNU Make 3.81 
* net-tools 1.60, netstat 1.42 (2001-04-15) 
* 6.0+20160213-1ubuntu1 
* 0.17-18ubuntu2 
* 1:1.2.8.dfsg-2ubuntu4.1 
* 1.0.2g-1ubuntu4.10 
* 2.6.0-11 
* bison (GNU Bison) 3.0.4 
* 2.4-3build2 
* 1.4.20-1ubuntu3.1 
* GNU Wget 1.17.1 built on linux-gnu
* diffstat version 1.61 
* chrpath version 0.16 
* socat version 1.7.3.1 on Feb 2 2016 21:25:06 
* XTerm(322) 
* autoconf (GNU Autoconf) 2.69 
* 2.4.6-0.1 
* tar (GNU tar) 1.28 
* UnZip 6.00 of 20 April 2009, by Debian. Original by Info-ZIP. 
* 6.1.0.dfsg.1-5 
* 1:1.2.8.dfsg-2ubuntu4.1 
* aabbbb
* aabbbb
* aabbbb
* aabbbb
* aabbbb
* aabbbb
* aabbbb
* aabbbb
