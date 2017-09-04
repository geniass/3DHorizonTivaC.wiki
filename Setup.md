## CCS
You need [Code Composer Studio](http://processors.wiki.ti.com/index.php/Download_CCS) to compile and upload the firmware.

Installing CCSv7 on fedora is problematic, since fedora has GLibc 2.25 installed, and the installer only supports up to 2.24 at the time of writing. I managed to install it in an Ubuntu VM, then copy the install directory over, which seems to work. It's probably easier to update CCS and install TivaWare (below) in the VM.

## TivaWare
Next, you need to install tivaware which provides driver libs for the launchpad board. This can be done through the [Resource Explorer](https://e2e.ti.com/support/development_tools/code_composer_studio/f/81/t/562638).

It looks like it's not necessary to recompile the libs (driverlib etc). It just works.

## Problems
*  I had to do this whole process twice before I got it working properley. The first time I only installed CCS in the VM, and not tivaware etc. After all this I got linker errors and compiler warnings for stuff in `driverlib/rom.h`. Then eventually CCS wouldn't start at all.
*  When importing a project, there are usually linker errors related to uartstdio symbols. This is because uartstdio.c is usually included as a virtual link with a hardcoded absolute path for some reason. So, delete `utils/uartstdio.c` and recreate the link to the file in TivaWare.