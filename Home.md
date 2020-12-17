# Implementation of D7AP Communication
### OS: Ubuntu 20.04.1
1. Run `git clone https://github.com/MOSAIC-LoPoW/dash7-ap-open-source-stack.git`
2. Download Cmake from the Ubuntu Software application
3. Download a gcc compiler [GNU arm Embedded](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)
4. Extract downloaded files from the "Downloads" directory to the "Home" directory
5. Run `mkdir build`
6. Run `cd build`
7. Run `cmake ../dash7-ap-open-source-stack/stack/ -DAPP_GATEWAY=y -DAPP_SENSOR_PUSH=y -DAPP_SENSOR_PULL=y -DAPP_SENSOR_ACTION=y -DTOOLCHAIN_DIR=../gcc-arm-none-eabi-9-2020-q2-update`
8. Run `make`