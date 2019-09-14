# Petalinux 2017.4 Work Flow on Personal Ubuntu Machine for EE382N-4

I had a local ubuntu machine, but you can get a free Ubuntu machine from:
* Google Cloud Platforms's free tier compute engine.
* Install virtualbox for a Ubuntu virtual machine.
* Duo-boot Ubuntu

The official instructions are [here](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_3/ug1144-petalinux-tools-reference-guide.pdf). This guide documents all the steps to install and use Petalinuxu to generate a DTB. I did this on Ubuntu 18.04 but the official supported version Ubuntu 16.04. I will detail the bug fixes to get Petalinux to work on Ubuntu 18.04.

You will need sudo access. Throughout the process, you have to make sure the petalinux installer and petalinux processes have access to your installation directory and petalinux files. **You will need chmod all relevant files described below to 700/755 and chown to your user.** This guide assumes you will make the correct chmod and chown settings for the files as you follow the guide or troubleshoot incorrect file permissions yourself.  

## Download the installers

Create a free Xilinx account, and from the [xilinx archive download site](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/archive.html), download the ```Petalinux 2017.4 Installer``` and ```ZED BSP``` under the ```2017.4``` tab. 

Download or move them to your ubuntu machine. 

# Install the dependencies

```
sudo apt-get install -y gcc git make net-tools libncurses5-dev tftpd zlib1g-dev libssl-dev flex bison libselinux1 gnupg wget diffstat chrpath socat xterm autoconf libtool tar unzip texinfo zlib1g-dev gcc-multilib build-essential libsdl1.2-dev libglib2.0-dev zlib1g:i386 screen pax gzip
```

| Tool/Library | Version |
| ----------- | ----------- |
| python      | Python 3.6.8 |
| dos2unix   |  	dos2unix 6.0.4 (2013-12-30)         |
| ip   |  	ip utility, iproute2-ss151103         |
| gawk   | GNU Awk 4.1.3, API: 1.1 (GNU MPFR 3.1.4, GNU MP 6.1.0)         |
| xvfb   | xorg-server 1.18.4         |
| git   | git version 2.7.4         |
| make   | GNU Make 3.81         |
| netstat   | net-tools 1.60, netstat 1.42 (2001-04-15)         |
| ncurses devel    |  	6.0+20160213-1ubuntu1         |
| tftp server    |  	0.17-18ubuntu2         |
| zlib devel (also, install 32-bit of this version)    |  	1:1.2.8.dfsg-2ubuntu4.1         |
| openssl devel    |  	1.0.2g-1ubuntu4.10         |
| flex   | 2.6.0-11         |
| bison   |  	bison (GNU Bison) 3.0.4         |
| libselinux | 2.4-3build2  |
| gnupg | 1.4.20-1ubuntu3.1  |
| wget | GNU Wget 1.17.1 built on linux-gnu. |
| diffstat | diffstat version 1.61  |
| chrpath | chrpath version 0.16  |
| socat | socat version 1.7.3.1 on Feb 2 2016 21:25:06  |
| xterm | XTerm(322)  |
| autoconf | autoconf (GNU Autoconf) 2.69  |
| libtool |  2.4.6-0.1  |
| tar  | tar (GNU tar) 1.28  |
| unzip | UnZip 6.00 of 20 April 2009, by Debian. Original by Info-ZIP.  |
| texinfo | 6.1.0.dfsg.1-5  |
| zliblg-dev  | 1:1.2.8.dfsg-2ubuntu4.1  |
| gcc-multilib  | 4:5.3.1-1ubuntu1  |
| build-essential  | 12.1ubuntu2  |
|  libsd11.2-dev  | 1.2.15+dfsg1-3  |
| libglib2.0-dev  | 2.48.2-0ubuntu1  |
| SDL-devel  | 1.2.15+dfsg1-3  |
| glibc-devel  | 12.1ubuntu2  |
| 32-bit glibc  | 4:5.3.1-1ubuntu1  |
| glib2-devel  | 2.48.2-0ubuntu1  |
| automake | automake (GNU automake) 1.15  |
|  screen  | Screen version 4.03.01 (GNU) 28-Jun-15  |
| pax  | 1:20151013-1  |
|  gzip  |  	gzip 1.6  |
| libtool-bin | 2.4+ |

## Run the PetaLinux installer

Have the installer and bsp in the same folder and cd into that folder to run the installer.
```
$ mkdir -p /opt/pkg/petalinux/
$ sudo chmod 755 /opt/pkg/petalinux 
$ ./petalinux-v2017.4-final-installer.run /opt/pkg/petalinux/
```
Go through the installer by pressing Q once you finish reading the agreement terms and answer yes. 

# Setup the Petalinux working environment
You should source the settings everytime you reboot.

```
$ source /opt/pkg/petalinux/settings.sh
```

Verify that the environment setting has been set:
```
$ echo $PETALINUX
$ /opt/pkg/petalinux
```

# Install Zed BSP
Make a directory for your petalinux projects
```
$ mkdir ~/petalinux
```

I used this petalinux-create command to create the project for lab 1:
```
petalinux-create -t project -n Lab_1 -s ./avnet-digilent-zedboard-v2017.4-final.bsp --template zynq
```

# Obtain the zed_master.dts

sftp into the LRC machines to get the zed_master.dts file found in ```/home/projects/courses/fall_19/ee382n-16715/arch/labs```
