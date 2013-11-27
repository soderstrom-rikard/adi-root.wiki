### Getting the prebuilt toolchain (from [[blackfin.uclinux.org|http://blackfin.uclinux.org/doku.php?id=toolchain:installing]])

The packages can be downloaded from [[adi-toolchain/files|http://sourceforge.net/projects/adi-toolchain/files/]]

##### GCC/binutils/gdb package
| Filename prefix                  | Optional/Required | Description  |
| -------------------------------- | ----------------- | ------------------------------------------ |
| blackfin-toolchain-2013R1-RC1    | Required          | GCC-4.3 of bfin-uclinux-xxx and bfin-linux-uclibc-xxx |
| blackfin-toolchain-2013R1-RC1_45 | Required          | GCC-4.5 of bfin-uclinux-xxx and bfin-linux-uclibc-xxx |
| blackfin-toolchain-elf-gcc-4.5-2013R1-RC1    | optional | GCC-4.5 of bfin-elf-xxx |
| blackfin-toolchain-elf-gcc-4.5-2013R1-RC1_45 | optional | GCC-4.5 of bfin-elf-xxx |

##### uClibc packages

Although which exact package you install depends on the functionality you require (default or extended functionality), you must only install just one per version (default or full, but not both) of GCC that installed.

| GCC version | Package name prefix                           | Description |
| ----------- | --------------------------------------------- | ----------- |
| GCC-4.3     | blackfin-toolchain-uclibc-default-2013R1-RC1  | default set of configuration options |
| GCC-4.3     | blackfin-toolchain-uclibc-full-2013R1-RC1     | extended set of configuration options (wchar/etc…) |
| GCC-4.5     | blackfin-toolchain-uclibc-default-2013R1_45-RC1 | default set of configuration options |
| GCC-4.5     | blackfin-toolchain-uclibc-full-2013R1_45-RC1    | extended set of configuration options (wchar/etc…) |

##### Latest and greatest

So in order to get the latest and greatest full installation I downloaded and extracted the following files
```bash
tar -xjf blackfin-toolchain-2013R1_45-RC1.i386.tar.bz2
tar -xjf blackfin-toolchain-2013R1-RC1.i386.tar.bz2
tar -xjf blackfin-toolchain-elf-gcc-4.3-2013R1-RC1.i386.tar.bz2
tar -xjf blackfin-toolchain-elf-gcc-4.5-2013R1_45-RC1.i386.tar.bz2
tar -xjf blackfin-toolchain-uclibc-full-2013R1_45-RC1.i386.tar.bz2
```
The order in which they are listed here is of great importance, the packages contains symlinks with relative paths that will corrupt the installation if pointing on different updates. Also note that the elf packages is for bare metal installations and we are doing a uclinux installation (thus they are optional).

##### Set PATH variable

While standing in the directory that you unpacked the tar-files above, execute

```bash
export PATH=$PATH:${PWD}/opt/uClinux/bfin-uclinux/bin:${PWD}/opt/uClinux/bfin-linux-uclibc/bin
which -a bfin-linux-uclibc-gcc
```

If there are more than one result from `which` above then please reset your path.

### Building U-boot

Now when we have a toolchain setup we are ready to build u-boot.

```bash
git clone http://git.code.sf.net/p/adi-u-boot/code u-boot
cd u-boot
make bf527-ezkit_config
make all
```
The first make command sets the current configration to `bf527-ezkit` and then the second compiles the target.