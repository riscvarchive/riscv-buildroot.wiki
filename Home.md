Welcome to the RISC-V Buildroot Wiki

The Master branch is a snapshot of the main Buildroot repository. All riscv updates are being added to the riscv-start branch.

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
