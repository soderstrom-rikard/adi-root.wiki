### Setup TFTP Server Ubuntu 13.10
The following is taken from [[Installing tftp server on ubuntu 10.04|http://irfantechinfo.blogspot.in/2013/09/installing-tftp-server-on-ubuntu-1004.html]], and the same setup works for 13.10

---

##### Install tftpd-hpa and related packages.

```bash
    $ sudo apt-get install xinetd tftpd-hpa
```

##### Check you have things installed:

```bash
    $ /usr/sbin/in.tftpd -V
    tftp-hpa 5.2, with remap, with tcpwrappers
```

##### Edit /etc/default/tftpd-hpa to the following (adding --create flag):

```bash
    TFTP_USERNAME="tftp"
    TFTP_DIRECTORY="/var/lib/tftpboot"
    TFTP_ADDRESS="0.0.0.0:69"
    TFTP_OPTIONS="--secure --create"
```

##### Restart tftpd-hpa service

```bash
    $ sudo service tftpd-hpa restart
```

##### Test tftp server

Local
```bash
    $ netstat -l -u | grep tftp
    udp        0      0 *:tftp                  *:*    
    $ sudo vim /var/lib/tftpboot/test
    ~ Write something in the file
    $ tftp -v localhost
    Connected to localhost (127.0.0.1), port 69
    tftp> get test
    getting from localhost:test to test [netascii]
    Received 13 bytes in 0.0 seconds [6012 bit/s]
    tftp> quit
```

External
```bash
    $ ifconfig | grep inet
          inet addr:10.0.2.15  Bcast:10.0.2.255  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fe28:6c3c/64 Scope:Link
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
    $ tftp -v 10.0.2.15
    Connected to 10.0.2.15 (10.0.2.15), port 69
    tftp> get test
    getting from 10.0.2.15:test to test [netascii]
    Received 13 bytes in 0.0 seconds [6012 bit/s]
    tftp> quit
```

### Flashing via Ethernet

Before U-Boot can be upgraded, a TFTP server must be set up on the host computer and the TFTP directory must contain the U-Boot image file. Also, U-Boot's environment variables must be setup to communicate with the TFTP server (see [[Setting up a TFTP Server|http://blackfin.uclinux.org/doku.php?id=setting_up_a_tftp_server]]).

When you load the file to your board, it'll go something like this:
```bash
bfin> tftp 0x1000000 u-boot.bin
Filename 'u-boot.bin'.
Load Address:  0x1000000
Loading:  ##########################
done
Bytes Transfered = 131120  (20030 hex)
```

For more information, consult the [[loading files via TFTP|http://blackfin.uclinux.org/doku.php?id=bootloaders:u-boot:tftp_loading_files]] page.

##### Testing

To test if you successfully loaded the bootloader, run the following

```bash
bfin> go 0x1000000
```

Or for the uImage

```bash
bfin> bootm
```

For information about upgrading an existing bootloader the page [[Upgrading u-boot|http://blackfin.uclinux.org/doku.php?id=bootloaders:u-boot:upgrading]] might be useful