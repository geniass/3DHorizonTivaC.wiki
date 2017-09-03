## CCS
You need [Code Composer Studio](http://processors.wiki.ti.com/index.php/Download_CCS) to compile and upload the firmware.

Installing CCSv7 on fedora is problematic, since fedora has GLibc 2.25 installed, and the installer only supports up to 2.24 at the time of writing. I managed to install it in an Ubuntu VM, then copy the install directory over, which seems to work.

## TivaWare
Next, you need to install tivaware which provides driver libs for the launchpad board. It seems like this is possible through the [Resource Explorer](https://e2e.ti.com/support/development_tools/code_composer_studio/f/81/t/562638).

Then it looks like you need to recompile the tivaware libs (driverlib, sensorlib etc) by importing them in CCS and building...

After all this I still get linker errors and compiler warnings for stuff in `driverlib/rom.h`