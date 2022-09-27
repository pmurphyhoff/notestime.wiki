# Day 1  
## morning  
### linux boot  
> Bitches Might Get Killed in Russia  
> BIOS, MBR, GRUB, Kernel, INIT, RunLevel  
> BIOS, POST, boot firmware, loads and runs bootloader  
> MBR, GRUB, boot loader located in MBR, finds the kernel, loads into RAM, starts it  
> Kernel, initializes devices and drivers, mounts filesystem, starts init  
> init, PID of 1, start of user space, first process, starts everything else  
> runlevel, 0-6, single user, 0=halt, 1=sinlge user, 2=multiuser,w/o networking, 3=mutliuser,networking,CLI, 4=unused, 5=GUI, 6=reboot  
### BIOS  
> first program, loaded from flash or ROM  
> POST, integrity checks  
> builds a device tree  
> finds and runs the first sector on the boot disk (MBR)  
> loads bootloader  
### MBR  
> very beginning of boot disk (which is 512 bytes, divided into 4 partitions)  
> each primary partition is 16 bytes  
> contains GRUB, Grand Unified Boot Loader  
> LILO possible, Linux Loader  
> MBR always ends with 55aa  
> sudo xxd -l 512 -g 1 /dev/sda  
> first 512 bytes of hard drive  
> MBR is 4 partitions, 2 TB max each  
> /dev/sda or vda or hda  
> du = disk usage, df = disk free, lsblk = list block devices  
> sudo dd if=/dev/sda of=MBRcopy bs=1 count=512  
> 512 MBR = 446 bootloader, 64 partition table (4 partitions of 16), 2 magic number (55aa)  
### GRUB  
> configurable boot loader  
> config file /boot/grub/menu.lst for 1, /boot/grub/grub.cfg for 2  
> Select OS, defaults to config file  
### kernel  
> uncompresses into RAM  
> mounts /  
> process 0, kthreadd  
> runs /sbin/init (systemd)  
> ls -l /sbin/init, used to tell if SYSV or systemd  
### init (sysv)  
> configures environment  
> 0-6 levels  
> /etc/inittab  
> /etc/init.d  
> S=start, K=kill  
> service <name> status start stop restart  
> rc = run commands  
> fields = unique identifier,runlevel,actions  
### init (systemd)  
> loads system in parallel from binaries  
> uses targets to point to dependencies  
> default.target (basically default runlevel)  
> systemctl get-default and set-default  
> systemctl list-dependencies  
> systemctl status start stop application.service  
> config files /etc/systemd /etc/systemd/system  
> /lib/systemd/system ls -l | grep -v wants | grep run  
> systemctl cat graphical.target  
### runlevels  
> ls -l /etc/rc<0-6>.d  
### partitions  
> block device to partition table to partition to filesystem  
> must have at least one partition  
> partition = logical segmentation of single storage device  
> MBR = master boot record, GPT = GUID Partition Table  
### shells  
> interactive login shells  
> user = ~/.bash_profile, ~/.profile  
> system = /etc/profile  
> interactive nonlogin shells  
> user = ~/.bashrc  
> system = /etc/bash/bashrc  
## afternoon  