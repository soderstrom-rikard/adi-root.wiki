### Prerequisites

1. An usb to ethernet cable ( I used [[ASIX AX88179 USB3.0 Ethernet|http://www.asix.com.tw/products.php?op=pItemdetail&PItemID=131;71;112]] but anyone should do.
2. A USB 2.0 Hub (or plug it in through your screen which is usally a 2.0 hub)
   The reason for this is that VirtualBox at present day (2013-11-22) does not support USB 3.0 devices
3. An ubuntu guest with win 7 host.

##### Connecting Cables

1. The uart cable shall on the board where it reads **UART** and then plug the usb cable directly in any usb port.
2. Connect the ethernet cable in the ethernet female on board, and the other end of the cable in the ASIX USB - Ethernet adapter.
3. Connect the USB-Ethernet Adapter to your screen (thus using the USB 2.0 hub from the screen) and connect the screen to your computer with a normal usb-cable.


### USB Filters (Settings/USB)

Add the following two filters

``` bash
Name        : Prolific Technology Inc. USB-Serial Controller D [0400]
Vendor ID   : 067b
Product ID  : 2303
Revision    : 0400
Manufacturer: Prolific Technology Inc.
Product     : USB-Serial Controller D
Serial No   :
Port        :
Remote      : No
```

```bash
Name        : ASIX Elec. Corp. AX88179 [0100]
Vendor ID   : 0b95
Product ID  : 1790
Revision    : 0100
Manufacturer:
Product     :
Serial No   :
Port        :
Remote      : Any
```

### Driver Installation (guest)

For driver installation of ASIX AX88179 do

1. Download [[ASIX AX88179 USB3.0 Ethernet|http://www.asix.com.tw/products.php?op=pItemdetail&PItemID=131;71;112]] Linux kernel 3.x/2.6.x Driver
2. Extract archive
3. Enter directory and execute `make`
4. Run `sudo make install`

The Prolific USB-Serial doesn't need a driver, just run
```bash
sudo modprobe usbserial vendor=0x067b product=0x02303
```
And its ready for use.

When you wish to use the asix driver, write
```bash
sudo modprobe asix
```