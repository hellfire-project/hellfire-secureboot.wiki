<p align="justify"> Before compiling the Hellfire Secureboot for the first time, you need to setup a building environment on your host machine. An install script will automatize the most of the steps. Around 900MB will be downloaded. </p>

## Prerequisites

* Ubuntu 64-bit 14.04 LTS or higher. It should work on Debian as well;
* A PIC32MZ supported board;
* Cables for the corresponding board. 

**Note**: The installation script supports only 64-bit systems.

## List of Packages to be Installed

* gcc-multilib;
* libc6:i386;
* libncurses5:i386;
* libstdc++6:i386;
* libexpat1-dev:i386;
* libX11-dev:i386;
* libXext-dev:i386;
* srecord;
* libconfig-dev;
* git.

## List of tools to be Installed

* MPLABX IPE.

## Running The Install Script

Install the git client.

```bash
sudo apt-get install git
```

Clone the Hellfire Secureboot repository.

```bash
git clone https://github.com/hellfire-project/hellfire-secureboot
```

<p align="justify">The git clone command will create a hellfire-secureboot folder. Now, you can perform the install-tools.sh script. This script will download and install the packages and tools needed to compile hellfire-secureboot. You can find the install-tools.sh script in the <i>hellfire-secureboot/bin</i> folder.</p>

```
chmod +x hellfire-secureboot/scripts/install-tools.sh
sudo hellfire-secureboot/scripts/install-tools.sh
```

Follow the instruction on the screen. You will need to restart your computer after the installation.

If you have any problem with the *install-tools.sh* script, please, install the tools and packages manually following the steps [[here | https://github.com/hellfire-project/hellfire-hypervisor/wiki/Configuring-The-Building-Environment-Manually]].