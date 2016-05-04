##Swig Development##
A swig wrapper file `cLibrary.i` has been created which wraps functions in `EcfGlobal.c` and `GCI_Phasor.c`.  When called correctly, `cLibrary.i` creates swig files which enable calling the C library functions from Java.  This code is optimized for OSX; however, there is also Linux code to perform the wrapping, it just hasn't been heavily tested. Ideally, the cLibrary file generates the SWIG files automatically when Eclipse is started or when the project is updated.  

However, currently this functionality is missing.  Instead, you must issue the command `mvn exec:exec` from the slim-curve root directory or launch Eclipse from the command line.  The reason for this is that Eclipse does not have the same set of environment variables when called from the command line versus the application icon.  Specifically, it is missing the root directory where swig was installed (`usr/local/bin`) for Homebrew.

###Future Development###
The SWIG shell script `makeSwig.sh` should be improved to generate the SWIG files correctly for Linux and to also include the necessary environment variables when Eclipse is launched via the application icon