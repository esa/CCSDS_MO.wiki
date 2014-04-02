### Prerequisites
The components are written in Java so a recent version of the Java Development Kit (at least version 1.5) is required.
[Apache Maven](http://maven.apache.org/) is used to build the components. If you are not familiar with Maven it is recommended that you spend [five minutes learning the basics of Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) before continuing as it will make understanding the build system a lot easier.

### Getting the code
Pre-built stable versions of the components are held in [Maven Central]() so, depending on what you are interested in, it might be that you only need some of the components.

The components are held in several source code repositories on the [ESA GitHub site](http://github.com/esa).
The following repositories are used to hold the component source:

* [MO XML repository](https://github.com/esa/CCSDS_MO_XML)
* [ESA Top level POM](https://github.com/esa/CCSDS_MO_POM)
* [ESA Java Stub generator](https://github.com/esa/CCSDS_MO_StubGenerator)
* [MAL and Service APIs](https://github.com/esa/CCSDS_MO_APIS)
* [Transports and Encodings](https://github.com/esa/CCSDS_MO_TRANS)
* [ESA Java MAL Implementation](https://github.com/esa/CCSDS_MO_MAL_IMPL)
* [ESA Example applications](https://github.com/esa/CCSDS_MO_APPS)


### Compiling
Each component repository contains a Maven build file (called a POM) so Maven should be used to build the components. However there is a dependency between the components so the build order is quite important.

The first time this is executed it may take some time as Maven will download all the required build components from the internet. Following builds should be much quicker.