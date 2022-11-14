Welcome to the thesis-docs wiki!
# Initial setup
## RT Linux
* You can either go to the link in the next list item or pull all the submodules using: `git submodule update --init --recursive`
* Build patched kernel via this resource: https://github.com/remusmp/rpi-rt-kernel
> 1. Clone RT linux repo
> 1. cd into repo and run make, compiling the kernel can take some time, anywhere between a few minutes and a few hours
> 1. burn image onto SD card using RPI imager: https://www.raspberrypi.com/software/
> 1. Confirm correct image by SSHing onto pi and run `uname -a` and confirm that PREEMPT_RT is present (sometimes this doesn't show up)
> 1. SSH onto the pi and run: `sudo apt update` and `sudo apt install rt-tests`
## ERT_LINUX for matlab target
* After patching kernel, go to: https://github.com/CTU-IIG/ert_linux
> 1. Clone the ERT linux target
> 1. CD into the ${CLONED_LOCATION}/ert_linux/ert_linux dir in matlab
> 1. `ert_linux_setup`
> 1. This will now give you the ert_linux.tlc when you use simulink's code generation tool
* In matlab, generate the code, this will most likely be using the matlab embedded coder tool: https://www.mathworks.com/products/embedded-coder.html
> 1. Use the ert_linux.tlc as the system target file
> 1. Use the cross compile target: `make_rtw CC=aarch64-linux-gnu-`, this is to compile the code for the rpi4
> 1. For more information: https://lintarget.sourceforge.net/, https://rtime.ciirc.cvut.cz/~sojka/blog/on-generating-linux-applications-from-simulink/
## RT Linux test
* Once you have your compiled binary, SCP it to the pi or copy it onto the SD card
> 1. Run your simulink model and use: sudo cyclictest --histogram=US
> 1. This will show the avg/min/max latencies the pi is experiencing in microseconds