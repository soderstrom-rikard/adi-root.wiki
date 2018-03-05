#### Partitions ([[Reference: stackoverflow|http://stackoverflow.com/questions/18856801/what-is-difference-between-u-boot-bin-and-uimage-bin]])

A very crude and general layout of an embedded system partition table is as follows.

1. Bootloader (**uboot.bin**)
2. Minimal partition for U-boots environmental variables
3. Kernel Partion (**UImage.bin**)
4. Root Filesystem (**rootfs.tar**)

##### Bootloaders

Every system needs a bootloader, ie a small program that loads the current kernel (Linux)

##### Kernel ( Mounted on /boot)

Once the kernel is loaded it needs a file system to operate upon, this is rootfs,

##### Rootfs ( Mounted on / )

And finally we have a complete system under the root (/) directory.

#### Communicate by UART

Find the vendor and product id of your usb connector by issuing
```bash
   $ lsusb
   Bus 001 Device 002: ID 80ee:0021 VirtualBox USB Tablet
   Bus 001 Device 003: ID 067b:2303 Prolific Technology, Inc. PL2303 Serial Port
   Bus 001 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub
```

So we have vendor id **067b** and product id **2303** 
```bash
   $ sudo modprobe usbserial vendor=0x067b product=0x2303
   $ ls -al /dev/tty* | grep -i USB
   crw-rw---- 1 root dialout 188,  0 Nov 18 11:24 /dev/ttyUSB0
```

If you aren't already in the group dialout (add yourself)
```bash
   $ sudo gpasswd --add YOUR_USERNAME dialout
```

Restart x (or logout and back in again), for the group update to take effect.
Power on your blackfin device and use kermit (or **screen**) to communicate with it
```bash
   $ kermit -l /dev/ttyUSB0 -b 57600 -C connect
   Connecting to /dev/ttyUSB0, speed 57600
    Escape character: Ctrl-\ (ASCII 28, FS): enabled
   Type the escape character followed by C to get back,
   or followed by ? to see other options.
   ----------------------------------------------------
   U-Boot 1.1.6-svn1273 (ADI-2008R1.5) (Jul 21 2008 - 00:29:36)

   CPU:   ADSP bf527-0.0 (Detected Rev: 0.0)
   Board: ADI BF527 EZ-Kit board
          Support: http://blackfin.uclinux.org/
   Clock: VCO: 525 MHz, Core: 525 MHz, System: 131 MHz
   RAM:   64 MB
   Flash:  4 MB
   In:    serial
   Out:   serial
   Err:   serial
   Net:   Blackfin EMAC
   MAC:   00:E0:22:FE:BB:23
   bfin> 

```

By default you need to hit **CTRL-C** in order to enter the bfin terminal, to avoid this run the following
```bash
   bfin> setenv autoload=no
   bfin> setenv bootdelay=-1
   bfin> saveenv
   Saving Environment to Flash...
   . done
   Un-Protected 1 sectors
   Erasing Flash...
   . done
   Erased 1 sectors
   Writing to Flash... done
   . done
   Protected 1 sectors
```

#### Configure Ethernet

Start with checking your current configuration
```bash
   bfin> printenv
   ...
   ethaddr=00:E0:22:FE:BB:23
   ethact=Blackfin EMAC
   bootfile=uImage
   gatewayip=192.168.0.1
   netmask=255.255.255.0
   ipaddr=192.168.0.115
   serverip=192.168.0.2
   dnsip=192.168.0.1
   ...
```
So we should connect to a server with ip address **192.168.0.2**
To do this, enter
```bash
   $ ifconfig eth2 192.168.0.2
```
Where `eth2` is your Ethernet interface.

In order to permantly store these changes write the following in `/etc/network/interfaces`
```
auto eth2
iface eth2 inet static
  address 192.168.0.2
  gateway 192.168.0.1
  netmask 255.255.255.0
  network 192.168.0.0
  broadcast 192.168.1.255
```