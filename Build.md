Now that you know your architecture and board configuration names, and also have all the necessary packages its time to build the root ;)

In general,
* The toolchain is built by buildscript/BuildToolChain script
* U-boot is build by setting the PATH to bfin toolchain, make bf527-ezkit_defconfig, make all
* Linux is built using buildroot, with external toolchain.

## Building from ADI Live sources

### Build toolchain

In this project there is a root level Makefile you can use

```bash
   make toolchain
```
It will put 
```bash
build
├── bfin-elf
├── bfin-linux-uclibc
├── bfin-uclinux
├── kernel_build
└── logs
```
In ADI root dir. Alternatively you could do it manually by
```bash
    export ADI_ROOT=${PWD}
    git clone git://git.code.sf.net/p/adi-buildroot/code sources/buildroot sources/buildroot
    git clone git://git.code.sf.net/p/adi-toolchain/blackfin sources/toolchain sources/toolchain
    git clone git://git.code.sf.net/p/adi-u-boot/code sources/u-boot sources/u-boot
    git clone git://git.code.sf.net/p/adi-linux/code sources/uclinux sources/uclinux

    ${ADI_ROOT}/sources/toolchain/buildscript/BuildToolChain \
                        -b ${ADI_ROOT}/build \
                        -k ${ADI_ROOT}/sources/uclinux \
                        -s ${ADI_ROOT}/sources/toolchain \
                        -u ${ADI_ROOT}/sources/u-boot
```

### Setting your path

Before continuing, you should configure your path, either by
```bash
   source configure.path
```
If you have a non-standard build location prepend the above command with `BUILD_ROOT=PATH_TO_YOUR_BUILD `
or simply export the path manually
```bash
   export PATH=~/github/adi-root/build/bfin-elf/bin:~/github/adi-root/build/bfin-uclinux/bin:~/github/adi-root/build/bfin-linux-uclibc/bin:${PATH}
```

### Building u-boot

##### Semi-automatic

```bash
   make BOARD=bf527-ezkit u-boot
```
In general it is `make BOARD=<board>` where `<board>` is the name of the header files in **include/configs/** directory.

##### Manually

```bash
   export BUILD_DIR=${ADI_ROOT}/build/u-boot
   mkdir -p ${BUILD_DIR}
   cd ${ADI_ROOT}/sources/u-boot
   make distclean
   make bf527-ezkit_config
   make all
```

Here `make <board>_config` will only generate the board configuration file from given config, and `make all` builds everything in current config. If you do not set `BUILD_DIR` variable, the make commands output will be in the local directory which is not a wanted situation.

### Building ADI-Buildroot distribution (uClinux distro replacement)

##### Semi-automatic

Unavailable

##### Manually

```bash
   export CROSS_COMPILE=bfin-uclinux-
   cd ${ADI_ROOT}/sources/buildroot
   make bf527-ezkit_defconfig
   make menuconfig
```

The cross-compile variable here says we want a flat file format,
therefore we use **bf527-ezkit_defconfig**, if we had used `bfin-linux-uclibc-`
in the cross-compile variable we should use **bf527-ezkit-fdpic_defconfig** instead.
For a list of available configs look in `${ADI_ROOT}/sources/buildroot/configs`

####### Setting the CROSS_COMPILE environment variable

| File format         | CROSS_COMPILE variable |
| ------------------- | ---------------------- |
| elf                 | bfin-elf-              |
| flat                | bfin-uclinux-          |
| fdpic               | bfin-linux-uclibc-     |

## Building with [[Buildroot|git://git.buildroot.net/buildroot]]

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
