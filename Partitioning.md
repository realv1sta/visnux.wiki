# Partitioning 🌳

This will be the longest page, **partitoning.**

To partition its pretty simple, most of the guides encourages you to use fdisk, but thats boring so we are going to use...

### Cfdisk 🌳

Cfdisk a TUI Partitioning tool, its a fan favorite and if you **dont know** how to partition, ill show you how!

First off, type lsblk so we dont mess up a random disk or even possibly your usb drive.

<img width="431" height="111" alt="image" src="https://github.com/user-attachments/assets/495f22ce-954c-41b1-a9e6-bcd846500ce3" />

So we are seeing what we are messing with, and we will going to partition our main disk, sda (you may have a different disk name, it can be nvme.)

And we are going to run: `cfdisk /dev/sda`

<img width="700" height="405" alt="image" src="https://github.com/user-attachments/assets/b8baefbd-cd2d-4004-b26e-5756b57f6fd8" />

Before we are doing changes to the partitions, partition according to ur bios.

### Bios/Legacy Paritioning 🌳

To partition in Legacy its **EXTREMELY** easy so im going to show you how.

We choose our disk and click 'Enter' on it 3 times.

<img width="700" height="405" alt="image" src="https://github.com/user-attachments/assets/6fde1838-a61f-457f-9ff8-34adc7506a2d" />

And go fully left and select 'Bootable'

<img width="700" height="405" alt="image" src="https://github.com/user-attachments/assets/ad16ea66-d22c-465e-8023-f0193e912bf5" />

After that, we are going to go on 'Write' and type 'Yes'

<img width="767" height="63" alt="image" src="https://github.com/user-attachments/assets/b67e3fea-4dd5-4f4f-adcf-2a6b11f0e8e1" />

And you should see this. When you do, you can safely quit.

We did partitions, but its not enough because we need to mount them.

In this tutorial, im going to use ext4 (you can use whatever you want but ill be mostly on ext4.)

So, first off we need to run `mkfs.ext4 /dev/<your-disk>`

<img width="653" height="233" alt="image" src="https://github.com/user-attachments/assets/a9519b26-0401-494e-9617-4a668d17c727" />

Then we will mount them, by running `mount /dev/<your-disk> /mnt`

<img width="311" height="41" alt="image" src="https://github.com/user-attachments/assets/bfbf7dbc-309d-4e53-9fc6-fda7a2ff6eab" />

Congratulations, **you partitioned** (Legacy only, you can move on to the next step)

[<---Previous](https://github.com/realv1sta/visnux/wiki/cloning-the-repo)|[Next--->](https://github.com/realv1sta/visnux/wiki/Entering-the-cloned-repo)

### UEFI Partitioning 🌳

To partition in UEFI, it has some extra steps, instead of making a partition bootable, we need an EFI partition, doubling the work.

So on cfdisk you need to click enter only once, why? We need to make an EFI partiton.

**Whats an EFI partition??**: An EFI partition is crucial on UEFI systems, without it, you cant boot into the system, this is your grubs and kernel's home.

Its recommended to use **1GB** for the EFI partition.

<img width="700" height="405" alt="image" src="https://github.com/user-attachments/assets/8215b8de-923a-4195-9669-07b1bb4a4d77" />

And go to the remaining free space, click Enter twice and that will be your root partiton.

<img width="700" height="405" alt="image" src="https://github.com/user-attachments/assets/0ea9767a-a97e-4001-ab04-385ed7b8898f" />

For now, the EFI partition has the type "Linux Filesystem" but we need to change that.

Highlight the EFI partition and go to 'Type'

<img width="700" height="405" alt="image" src="https://github.com/user-attachments/assets/33c5fd84-46fb-4ab6-83e9-c9cd0c075e34" />

You should see this.

Then, you need to select 'EFI System' on the very top of the list and click Enter.

<img width="700" height="405" alt="image" src="https://github.com/user-attachments/assets/877f002c-2aac-4485-8f40-095a8f5e9be4" />

And then, you should see this by now.

<img width="700" height="405" alt="image" src="https://github.com/user-attachments/assets/41ef0a58-834c-46ff-a516-88a65b77dbe6" />

Congratulation, you partitioned, but not mounted. so we go to 'Write' and then write Yes

<img width="666" height="67" alt="image" src="https://github.com/user-attachments/assets/9c4f9b6c-3513-4a69-b64a-038150fff112" />

You should see this, and now you can again quit safely.

First lets make the filesystems (ill use ext4 for this tutorial but you can use anything, and for the filesystem FAT32 but again you can use anything.)

For your root partition, you need to run `mkfs.ext4 /dev/<your-root-partition>`
And for your efi partition, you need to run `mkfs.fat -F32 /dev/<your-efi-partition>`

**IMPORTANT!**: DONT confuse the partitions because the installer WILL fail (not may)

<img width="660" height="265" alt="image" src="https://github.com/user-attachments/assets/776be4d1-f524-45df-9db9-a8c2f14ca9b4" />

After doing that, we will mount them

For the root partition, we will run `mount /dev/<your-root-partition> /mnt`
And for your efi partition, we will run `mount /dev/<your-efi-partition> /mnt/boot/efi --mkdir`

<img width="450" height="54" alt="image" src="https://github.com/user-attachments/assets/4c197aec-818b-475d-9fa9-2c4abe09be65" />

And congratulations, you **ACTUALLY did partitioning**

[<---Previous](https://github.com/realv1sta/visnux/wiki/cloning-the-repo)|[Next--->](https://github.com/realv1sta/visnux/wiki/Entering-the-cloned-repo)
