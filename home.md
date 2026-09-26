# Visnux Linux Wiki!

This is the Visnux Linux Wiki, this will be a guide on
how to install Visnux Linux Properly!

## Steps

1.0 What is Visnux Linux?

2.0 Installing Visnux Linux
> 2.1 Booting into the iso

> 2.2 Cloning the Repository

> 2.3 Partitioning the Disk

> > 2.3.1 BIOS/Legacy Partitoning
> > 2.3.2 UEFI Partitoning

> 2.4 CD'ing into the repository and running the installer

> 3.0 Conclusions

## 1.0 What is Visnux Linux?

Visnux Linux is a arch/artix mix including init freedom as: systemd/openrc/runit.

Previous versions had the tree logo, now its the tux penguin logo.

Installation is pretty simple so lets get into it!

## 2.0 Installing Visnux Linux

To install Visnux Linux, you need to have a USB Drive (Recommended 8GB) and flash it

using: BalenaEtcher, Rufus, Ventoy (or other tools to make your usb bootable)

### **IMPORTANT!**: 
Access the github README for the google drive link to install the iso

## 2.1 Booting into the iso
To boot into the iso from your usb, enter the bios and spam/hold the F11 key (or F2, ESC, DEL, depends on your
motherboard)

Then go to your boot menu and put your usb to boot first.

To save, press: F10

## 2.2 Cloning the Repository
To clone the repository, you need some sort of internet connection

to check it, run the command

`ping -c 3 1.1.1.1`

if the pings worked, you can clone the repository by typing:

`git clone https://github.com/realv1sta/visnux.git`

and you are good to go!

## 2.3 Partitioning the Disks
In the Visnux installer, it does not have auto-partitioning, so you got to do it yourself..
### IMPORTANT!:
Partition your disks according to your bios. Its REALLY important.

## 2.3.1 BIOS/Legacy Partitioning
To partition in BIOS, its recommended to partition them in cfdisk for a TUI Interface.
To start partitioning, run the command:

`cfdisk`

and then choose MBR.

After you partitioned your drives, you got to mount them.

To mount, run these commands:

`mkfs.ext4 /dev/sdX`(or your disk)

`mount /dev/sdX /mnt`

Then you are set!

## 2.3.2 UEFI Partitioning
To partition in UEFI, its recommended to use cfdisk for a TUI interface.

To start partitoning, run the command:

`cfdisk`

and choose GPT

(Recommended to have a 1GB EFI Partition)

After partitioning, you got to mount your drives

To mount them, run these commands:

`mkfs.ext4 /dev/sdX` (or your preferred root partition)
`mkfs.fat -F32 /dev/sdX` (or your preferred EFI partition)
`mount /dev/sdX /mnt` (the root partition)
`mount /dev/sdx /mnt/boot/efi --mkdir` (the EFI partition)

Then you are set!

## 2.4 CD'ing into the repository and running the installer
The last step, cd'ing into the repository and running the installer.

To cd and run the installer, type the following commands:

`cd visnux`
`chmod +x visnuxinstall.sh`
`./visnuxinstall.sh`

After running them, you are set!

## 3.0 Conclusions

After following this small wiki, you will be able to install it with ease.

Install Visnux. Larp Better -v1sta_