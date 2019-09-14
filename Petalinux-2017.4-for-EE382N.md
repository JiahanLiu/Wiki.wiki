# Petalinux 2017.4 Work Flow on Personal Ubuntu Machine for EE382N-4

I had a local ubuntu machine connected to the UT network and was able to sftp into it from my zedboard since my zedboard was on the UT network. You can get a free Ubuntu machine from:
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

# Create Project using Zed BSP
Make a directory for your petalinux projects
```
$ mkdir ~/petalinux
```

I used this petalinux-create command to create the project for lab 1:
```
petalinux-create -t project -n Lab_1 -s ./avnet-digilent-zedboard-v2017.4-final.bsp --template zynq
```

If you cannot create the project, it's likely that your file ownership and permissions are set correctly. I used chmod 700 and chown to my user.

# Obtain the zed_master.dts

Intall sftp on to your machine.
 
sudo sftp into the LRC machines to get the zed_master.dts file found in `/home/projects/courses/fall_19/ee382n-16715/arch/labs`

```
sftp> cd /home/projects/courses/fall_19/ee382n-16715/arch/labs
sftp> get zed_master.dts
```

## Configure the Petalinux Project

Sudo Sftp into your LRC machine and copy your entire vivado project. 

Run the `petalinux-config --get-hw-description=~/vivado/Lab_1/Lab_1.sdk/system_wrapper_hw_platform_0/ -p ~/petalinux/Lab_1/`. Note the `--get-hw-description` field should match the path which you copied your vivado project into. 

Choose `Image Packaging Configuration` and then `Root File System Type` and `SD Card`. Exit and wait for the process to run. 

## Build the device tree
```
petalinux-build -c device-tree
```

### For Ubuntu 18.04 fix issue with generating DTB

In Ubuntu 18.04 there is a bug that prevents dtb from building. To fix this find all the `sanity.bbclass` inside your `/opt/pkg/pentalinux` directory and change the `sanity_check_locale` function in all four locations.

```
$ find . -name "sanity.bbclass"
./components/yocto/source/microblaze_lite/layers/core/meta/classes/sanity.bbclass
./components/yocto/source/arm/layers/core/meta/classes/sanity.bbclass
./components/yocto/source/microblaze_full/layers/core/meta/classes/sanity.bbclass
./components/yocto/source/aarch64/layers/core/meta/classes/sanity.bbclass
```

Add the return statement before the `sanity_check_locale` function does anything. The final function should look like:

```
def sanity_check_locale(d):
    """
    Currently bitbake switches locale to en_US.UTF-8 so check that this locale actually exists.
    """
    return # disabling check
    import locale
    try:
        locale.setlocale(locale.LC_ALL, "en_US.UTF-8")
    except locale.Error:
        raise_sanity_error("You system needs to support the en_US.UTF-8 locale.", d)
```

You can find the dtb file in 
```
./images/linux
```

## Merge the DTB files
First decompile the dtb into an editable source file:
```
dtc –I dtb –O dts –o system.dts system.dtb
```
Copy the Master .dts to this working directory. Do not edit the master file.
```
cp ../zed_master.dts     zed_copy.dts
```

Edit the zed_copy.dts file. Remove the entire amba_pl section. Replace it with the amba_pl section from the system.dts file that was created earlier. 

To compile the modified zed_copy.dts into an updated .dtb file use the following command:
```
dtc   –I dts   –O dtb   –o system.dtb     zed_copy.dts
```

# Get your .dtb file from your Ubuntu Machine to your Zedboard

Install sftp server on your machine following:
[guide part 1](https://linuxconfig.org/how-to-setup-ftp-server-on-ubuntu-18-04-bionic-beaver-with-vsftpd) 
[guide part 2](https://linuxconfig.org/how-to-setup-sftp-server-on-ubuntu-18-04-bionic-beaver-with-vsftpd)

Now go into your zedboard and sftp into your ubuntu machine and get the `system.dtb` and `zed_master.dts` file and put it into the `/media/ee382n/` directory.

If this is the first time you want to make the ee382n directory and mount it. You will have to mount every time you reboot.
```
cd /media
mkdir ee382n
cd ee382n
mkdir BOOT
mount /dev/mmcblk0p1 BOOT/
```
```
sftp <your Ubuntu Machine Username>@<your Ubuntu Machine's IP on UT Network'
 
sftp> cd petalinux/Lab_2/images/linux
sftp> get system.dtb
sftp> get system_wrapper.bit
sftp> quit
```
You need move the current .dtb and .bit files to dated backup files:
```
mv uImage-zynq-zed.dtb    uImage-zynq-zed.dtb.3.11.18
mv system_wrapper.bit      system_wrapper.3.11.
```
Now copy the new files to this directory.
```
cp ../system_wrapper.bit   ./
cp ../system.dtb     uImage-zynq-zed.dtb
```
Reboot the system to see results. For lab 1, the blue light is a good sanity indicator.
