SLIM-Curve-related code is currently split into several repositories, at least three of which will be merged (see issues [#11](https://github.com/slim-curve/slim-curve/issues/11), [#12](https://github.com/slim-curve/slim-curve/issues/12), [#13](https://github.com/slim-curve/slim-curve/issues/13)).

The current repositories are:

## [slim-curve/slim-curve](https://github.com/slim-curve/slim-curve)

*   Main project C code
*   Code to call SLIM Curve from MATLAB
    *   See issue [#14](https://github.com/slim-curve/slim-curve/issues/14)
*   Standalone executable wrapper for the library
    *   depends on iniparser; embeds source code
    *   See issue [#15](https://github.com/slim-curve/slim-curve/issues/15)

The `slim-curve` repository houses the main C library of curve fitting algorithms. The goal is for common mathematical routines to live fully in C, and be shared between TRI2 and the ImageJ plugin. While we have made an effort to achieve that ideal, there is still some algorithmic development going on in TRI2, which hasn't yet "trickled down" to SLIM Curve. But we can move code from TRI2 to SLIM Curve on an "as needed" basis if users request a particular feature of TRI2 within the ImageJ SLIM Curve plugin.

## [slim-curve/slim-curve-java](https://github.com/slim-curve/slim-curve-java)

*   Java code for calling SLIM Curve via JNI (formerly JNA)
*   See issues [#12](https://github.com/slim-curve/slim-curve/issues/12) and [#18](https://github.com/slim-curve/slim-curve/issues/18)

## [slim-curve/slim-curve-java-test](https://github.com/slim-curve/slim-curve-java-test)

*   Code for testing SLIM Curve-java
*   Has both manual tests and unit tests
*   See issue [#13](https://github.com/slim-curve/slim-curve/issues/13)

## [slim-curve/slim-curve-test](https://github.com/slim-curve/slim-curve-test)

*   C code for testing the SLIM Curve package
*   Replicates core SLIM Curve source code
*   See issue [#11](https://github.com/slim-curve/slim-curve/issues/11)

## [slim-curve/curve-fitter](https://github.com/slim-curve/curve-fitter)

*   Curve fitting Java library; supports multiple different fitting libraries, one of which being SLIM Curve (via JNA; not using `slim-curve-java` currently)
*   See issue [#19](https://github.com/slim-curve/slim-curve/issues/19)

The idea of the `curve-fitter` project was that it made the fitting algorithms pluggable. So you could use SLIM Curve, but alternately could use a pure-Java routine such as the LMA library that SLIM Plotter uses. Our current thinking is to eliminate this layer, instead relying completely on SLIM Curve as the fitting code we rely upon. Reasoning: there is a burden to maintaining this extra "fitter-agnostic" layer, in that it instills an increased level of inflexibility to the API. I.e.: every time a new feature is added to SLIM Curve, the `curve-fitter` library must be updated to expose API corresponding to that new feature; and then none of the other fitter implementations (e.g., LMA) necessarily provide that feature so then you're throwing `UnsupportedOperationException` or graying out UI controls and so on. It's more work for very little benefit. So in the long term, we plan to phase out the `curve-fitter` component completely.

## [slim-curve/slim-plugin](https://github.com/slim-curve/slim-plugin)

*   [SLIM Curve plugin for ImageJ](http://fiji.sc/SLIM_Curve)
*   See [its list of issues](https://github.com/slim-curve/slim-plugin/issues)

## [uw-loci/slim-plotter](https://github.com/uw-loci/slim-plotter)
*   LOCI's old [SLIM Plotter](http://loci.wisc.edu/software/slim-plotteR) program
*   We may migrate features from SLIM Plotter into the SLIM Curve plugin for ImageJ in the future

## [maven-nar/nar-maven-plugin](https://github.com/maven-nar/nar-maven-plugin)

*   Maven plugin for building native C code using Maven

There will probably be improvements needed to the NAR plugin (which is responsible for compiling native code using Maven) to fully support the SLIM Curve codebase. We need these NAR archives for use as dependencies for Java projects, but we also want to compile the shared libraries themselves as painlessly as possible, for consumption by other native code. So we'll have to make sure both our use cases are fulfilled.

## [scijava/native-lib-loader](https://github.com/scijava/native-lib-loader)

*   Code for loading native libraries out of JAR & NAR files

The SciJava Native Lib Loader library unpacks and loads native libraries out of JAR/NAR files. Native code doesn't need it, but the ImageJ SLIM Curve plugin does, in order to access SLIM Curve. However, there is another way of doing it: we could provide the native libraries directly on the update site without packing them into NARs at all. It is worth investigating the pros and cons of these two approaches and deciding which one is more logical for the project, and for ImageJ2 in general as time goes on.
