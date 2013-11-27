To find out the configuration options for your architecture you first need to know your hardware.
(On blackfin boards you can read this directly on the board).

In our case our hardware architecture is **Blackfin 527C**,
so or arch configuration variable is **BR2_bf527**

If you have a different architecture you can find your configration name by
##### Listing all available processors
```bash
ls -al buildroot/arch/Config.in* | cut -c 72-
```
Outputs
```bash

aarch64
arc
arm
avr32
bfin
m68k
microblaze
mips
nios2
powerpc
sh
sparc
x86
xtensa
```
Here bfin is an alias for blackfin, but you also have other processors.

##### Get the configuration name
```bash
cat buildroot/arch/Config.in.bfin | grep 527
```
This will output
```bash
config BR2_bf527
	bool "bf527"
	default bf527		if BR2_bf527
```

Where **config BR2_bf527** gives you the configuration name **BR2_bf527**