Welcome to the ralink-uboot wiki!

Building instructions:  
Use toolchain/buildroot-gcc342 from SDK and point to bin directory within toolchain with following environment variables:

    export CONFIG_CROSS_COMPILER_PATH=/home/user/toolchain/buildroot-gcc342/bin
    export PATH=/home/user/toolchain/buildroot-gcc342/bin:$PATH
