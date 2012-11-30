Tutorial
==

Starting with https://github.com/Hexxeh/rpi-firmware/commit/6b437596141c19718f9ed23ec7b51a3da21d95a5, the RaspberryPi GPU firmware has been updated with a memory allocation and execution API on mailbox property interface.  This allows VideoCore binary code to be uploaded and executed.   Whilst there is no documented access to internal software and hardware services, this still enables the vector integer unit to be used to execute kernels.

## Running your first Kernel

### Preparing Linux with Appropriate Firmware Version
- Prepare an SD card with the latest raspbian (2012-10-28-wheezy-raspbian.img or later).
- Boot and go thru rasp-config to configure as desired.
- Update your GPU firmware to a version supporting the required Mailbox property interface:

```
    sudo apt-get update
    sudo wget http://goo.gl/1BOfJ -O /usr/bin/rpi-update && sudo chmod +x /usr/bin/rpi-update
    sudo apt-get git-core
    sudo rbi-update
    sudo reboot
    sudo rpi-update d27ca   # or a later version, see https://github.com/Hexxeh/rpi-firmware/commits/next
```

### Configure CMA settings
Required for the newer firmware images - see: http://www.raspberrypi.org/phpBB3/viewtopic.php?f=29&t=19334.

- add to /boot/cmdline.txt

```
    coherent_pool=2M cma=2M smsc95xx.turbo_mode=N
```

- add to /boot/config.txt

```
    gpu_mem_256=160
    gpu_mem_512=316
    cma_lwm=16
    cma_hwm=32
```
- Reboot your pi.

### Run a demo
```  
    mkdir videocoretest
    cd videocoretest
    sudo mknod char_dev c 100 0
    wget https://github.com/raspberrypi/linux/blob/rpi-3.6.y/arch/arm/mach-bcm2708/include/mach/vcio.h
    wget https://dl.dropbox.com/u/3669512/temp/mailbox.c
    wget https://dl.dropbox.com/u/3669512/temp/alpha.bin
```
- edit mailbox.c
  change #include ".../vcio.h"
  to     #include "vcio.h"