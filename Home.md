# Welcome to the MILK wiki!

Here you will find basic information on how to **compile** and **boot** the MILK kernel.

## Dependencies
To successfully compile and boot the kernel you will need to have a machine or a virtual machine that runs on the x86 architecture.\
Currently the wiki only gives information to compile the system from source on a linux based distro, although it is completely possible to compile the kernel in the WSL shell, for instructions on how to install WSL see this [link](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
### For Linux/GNU users:
you will need to have the following packages installed and running on the latest version on your linux machine\
`   binutils,
    gcc,
    grub-common,
    make,
    nasm,
    xorrisso,
    git
`
If these packages are not present on your machine then you can install them using your package manager, for instance for apt that would be:\
`sudo apt-get install binutils gcc grub-common make nasm xorrisso git`

## Compilation
To compile the kernel you first need to clone the source from github using the following command:\
`git clone https://www.github.com/devbrones/milk`

Then change the working directory to the downloaded folder using:\
`cd milk`

Then simply enter the command `make all` to compile the code into a ISO file.\
The ISO will appear as kilm.iso in your file system.

## Boot the Kernel

To boot the recently compiled ISO disk image you need to have a available installation medium, this could be anything from a USB Thumb Drive or a CD/DVD, to a Floppy disk or a external Hard Drive. The installation process may vary depending on what system you are running.

### For Linux/GNU users:
Run the following commands in your command line interpreter of choice:\
`sudo fdisk -l` to find your installation medium, usually this will be labeled as `/dev/sdb`, `/dev/fd` or `/dev/cdrom`.

Then to burn the ISO file to your medium:\
`sudo dd if="kilm.iso" of="<the device address>"`

### For Windows users:
Download the program `Rufus` from the official rufus website: https://rufus.ie/

Install and open the software to your machine.\
Then select the output device, such as `E:`, or `F:` or any other medium.\
Select the ISO file by pressing the SELECT button and navigating to your download folder.\
Press START to start the writing process.\
When rufus has finished, unmount and unplug your medium.

## Boot from the drive




