SLIM-Curve-related code is currently split into eight repositories. Currently, the code is scattered and needs to be reconciled. At least three (maybe more) of the following repositories will disappear (see issues [#11](https://github.com/slim-curve/slim-curve/issues/11), [#12](https://github.com/slim-curve/slim-curve/issues/12), [#13](https://github.com/slim-curve/slim-curve/issues/13)).

The current repositories are:

1.  [slim-curve/slim-curve](https://github.com/slim-curve/slim-curve)
    *   Main project C code
    *   Code to call SLIM Curve from MATLAB
        *   See issue [#14](https://github.com/slim-curve/slim-curve/issues/14)
    *   Standalone executable wrapper for the library
        *   depends on iniparser; embeds source code
        *   See issue [#15](https://github.com/slim-curve/slim-curve/issues/15)

2.  [slim-curve/slim-curve-java](https://github.com/slim-curve/slim-curve-java)
    *   Java code for calling SLIM Curve via JNI (formerly JNA)
    *   See issues [#12](https://github.com/slim-curve/slim-curve/issues/12) and [#18](https://github.com/slim-curve/slim-curve/issues/18)

3.  [slim-curve/slim-curve-java-test](https://github.com/slim-curve/slim-curve-java-test)
    *   Code for testing SLIM Curve-java
    *   Has both manual tests and unit tests
    *   See issue [#13](https://github.com/slim-curve/slim-curve/issues/13)

4.  [slim-curve/slim-curve-test](https://github.com/slim-curve/slim-curve-test)
    *   C code for testing the SLIM Curve package
    *   Replicates core SLIM Curve source code
    *   See issue [#11](https://github.com/slim-curve/slim-curve/issues/11)

5.  [slim-curve/curve-fitter](https://github.com/slim-curve/curve-fitter)
    *   Curve fitting Java library; supports multiple different fitting libraries, one of which being SLIM Curve (via JNA; not using `slim-curve-java` currently)
    *   See issue [#19](https://github.com/slim-curve/slim-curve/issues/19)

6.  [scijava/native-lib-loader](https://github.com/scijava/native-lib-loader)
    *   Code for loading native libraries out of JAR & NAR files

7.  [slim-curve/slim-plugin](https://github.com/slim-curve/slim-plugin)
    *   [SLIM Curve plugin for ImageJ](http://fiji.sc/SLIM_Curve)
    *   See [its list of issues](https://github.com/slim-curve/slim-plugin/issues)

8.  [uw-loci/slim-plotter](https://github.com/uw-loci/slim-plotter)
    *   LOCI's old [SLIM Plotter](http://loci.wisc.edu/software/slim-plotteR) program
    *   We may migrate features from SLIM Plotter into the SLIM Curve plugin for ImageJ in the future
