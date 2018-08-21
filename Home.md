# Welcome to the riscv-buildroot wiki

The Master branch is a snapshot of the main Buildroot repository. All riscv updates are being added to the riscv-start branch.

[Building](#building)  
[Changes](#changes)  
[TODO](#todo)  

## Building
To build a riscv64 toolchain, kernel and root filesystem:

Get the repository

    git clone https://github.com/riscv/riscv-buildroot
    cd riscv-buildroot
    git checkout riscv-start

Configure Buildroot

    make menuconfig

Set the following configuration options:
* Target options -> Target Architecture -> RISCV64
* Kernel -> Kernel version -> Custom Git repository
* Kernel -> URL of custom repository -> https://github.com/riscv/riscv-linux.git
* Kernel -> Custom repository version -> riscv-linux-4.15
* Kernel -> Kernel configuration -> Use the architecture default configuration
* Toolchain -> Kernel Headers -> Same as kernel being built
* Toolchain -> Custom kernel headers series -> 4.15.x

Build the system

    make

The kernel image and root filesystem can then be found in output/images/.

## Changes
21st August 2018
- Allow toolchains to be built against custom kernel headers. This allows toolchains to built against custom kernel headers without building a full kernel (particularly useful for RISCV toolchain builds where updated kernel headers may not have made it into the mainline kernel yet).

15th August 2018
- Added basic riscv64 support for configuration and building of a system using a Buildroot generated glibc cross toolchain.
- Added riscv32 configuration support ready for future implementation.

## TODO

1. Allow for configuration of custom kernel header sources so that a riscv64 toolchain can be built against the headers from the riscv-linux repository without having to build a kernel.
2. Integrate the Berkeley Boot Loader (bbl) for kernel image generation.