Welcome to the PPERobotECE wiki!
# Software installation for setting the cross compilation and the Linux environment.

## After installing Linux:
*  `sudo apt-get update`
* `sudo apt install git`
* You need to install mbed-cli try `pip install mbed-cli`(you may need to add `sudo -H` before)
Check if it worked by typing `mbed -h`
if not then you need to install it manually by cloning `git clone https://github.com/ARMmbed/mbed-cli`
and then you need to go inside the mbed-cli folder that you just cloned and run the script by typing`python setup.py install` you may will need to first install python
* create an new program for mbed OS5 `mbed new folder_name` this will create your working folder(it may take a few minutes)[more info here](https://docs.mbed.com/docs/mbed-os-handbook/en/5.1/dev_tools/cli/)
* download the GCC_ARM embedded toolchain [download here](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)
unzip it 
* go into the working folder that you created and the link the GCC_ARM embedded toolchain
`mbed config -G "/home/remy/gcc-arm-none-eabi-7-2018-q2-update-linux/gcc-arm-none-eabi-7-2018-q2-update/bin"`
* to compile your cpp code you use `mbed compile -m auto -t GCC_ARM` [more info here](https://docs.mbed.com/docs/mbed-os-handbook/en/5.1/dev_tools/cli/) the board has to be connected to your computer
* 






