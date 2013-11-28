Now that you know your architecture and board configuration names, and also have all the necessary packages its time to build the root ;)

In general,
* The toolchain is built by buildscript/BuildToolChain script
* U-boot is build by setting the PATH to bfin toolchain, make bf527-ezkit_defconfig, make all
* Linux is built using buildroot, with external toolchain.

### Build toolchain
In this fork of buildroot, a minimal configration file can be located at ` configs/blackfin_527_defconfig `

Run
```bash
make menuconfig
```

1. Load `$BUILDROOT/configs/blackfin_527_defconfig`
2. Under `Target Options`, verify that `Target Architecture (Blackfin)` and `Target CPU (bf527)`
3. Save as `$BUILDROOT/.config` and exit

Run
```bash
make
```

If you have followed all the [[Prerequisites|prerequisites]] then you should now have a built toolchain

If you have removed any packages or made any mayor changes in the config when its already built, issue
```bash
make clean all &> build.log
```
This will also save both stdout and stderr to the file build.log

### Build u-boot
Repeat the process as for the toolchain and change number 3 to

3. Enter `Bootloaders` and select by hitting `y` the `U-Boot` entry
4. Edit `boardname` entry to `bf527-ezkit`
5. Save as `$BUILDROOT/.config` and exit

### Build uclinux
