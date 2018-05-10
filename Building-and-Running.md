# Building The System
The system only supports x86 architecture for now. You will need a i386 (or i686) cross compiler to build the system. I don't really remember the full requirements to build the system. [Here](https://wiki.osdev.org/GCC_Cross-Compiler)'s the guide I have followed. In addition to that guide, you may need to install 'GRUB' and 'xorriso' too.

## Cross compiler base directory
I have installed my cross-compiler binaries into ~/opt/cross folder. In the `config.sh` file, you may have to change CROSS_COMP_BASE variable into the directory where you have installed cross-compiler binaries. 

## Prefix
Cross-compiler binaries are prefixed with `i686-elf-` in my system. You may have to change this prefix in the `config.sh` file if you will be using another executable file format.

# Running The System
QEMU and VirtualBox works fine. You will need to add an ATA drive and use the iso disk image file to boot. (The ATA drive is not really used in the current version. But there's code that reads ATA drives in the repository, so it will be used in the near future, lol.)