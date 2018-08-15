Welcome to the RISC-V Buildroot wiki!

The Master branch is a snapshot for the main Buildroot repository. All riscv updates are being added to the riscv-start branch.

To build a riscv64 toolchain and kernel:

`git clone https://github.com/riscv/riscv-buildroot`
`cd riscv-buildroot`
`git checkout riscv-start`
`make menuconfig`

Set the following configuration options:
* Target options -> Target Architecture -> RISCV64
* Kernel -> Kernel version -> Custom Git repository
* Kernel -> URL of custom repository -> https://github.com/riscv/riscv-linux.git
* Kernel -> Kernel configuration -> Use the architecture default configuration
* Toolchain -> Kernel Headers -> Same as kernel being built
* Toolchain -> Custom kernel headers series -> 4.15.x

`make`

