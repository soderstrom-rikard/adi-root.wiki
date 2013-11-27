### Find your board

For blackfin 527 there are currently two board configs available
* bf527-ezkit
* bf527-ezkit-v2

Where v2 is the newer version of the blackfin 527 board.

Anyways if you have a different board you can find its name here
```bash
wget ftp://ftp.denx.de/pub/u-boot/u-boot-2013.10.tar.bz2
tar -xvjf u-boot-2013.10.tar.bz2
vim u-boot-2013.10/boards.cfg
```
The path for your version of uboot can be found in buildroot/boot/uboot/uboot.mk by combining UBOOT_SITE and UBOOT_SOURCE variables.