### Prerequisites
The components are written in Java so a recent version of the Java Development Kit (at least version 1.5) is required.
[Apache Maven](http://maven.apache.org/) is used to build the components. If you are not familiar with Maven it is recommended that you spend [five minutes learning the basics of Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) before continuing as it will make understanding the build system a lot easier.

Pre-built stable versions of the components are held in [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22int.esa.ccsds.mo%22) so, depending on what you are interested in, it might be that you only need to build some of the components.

Many other build systems, such as Apache Ant and Gradle, can access Maven Central so you might find your preferred build system supports using the pre-built versions directly.
### Getting the code
The components are held in several source code repositories on the [ESA GitHub site](http://github.com/esa).
The following repositories are used to hold the component source:

* [MO XML repository](https://github.com/esa/CCSDS_MO_XML)
* [ESA Top level POM](https://github.com/esa/CCSDS_MO_POM)
* [ESA Java Stub generator](https://github.com/esa/CCSDS_MO_StubGenerator)
* [MAL and Service APIs](https://github.com/esa/CCSDS_MO_APIS)
* [Transports and Encodings](https://github.com/esa/CCSDS_MO_TRANS)
* [ESA Java MAL Implementation](https://github.com/esa/CCSDS_MO_MAL_IMPL)
* [ESA Example applications](https://github.com/esa/CCSDS_MO_APPS)

Each of the above links to a GitHub repository, you should clone the ones you need and build them as described below.

### Compiling
Each component repository contains a Maven build file (called a POM) so Maven should be used to build the components. However there is a dependency between the components so the build order is quite important. The list below gives the dependencies for each component group:

* ESA Top level POM
  * No dependencies
* MO XML repository
  * ESA Top level POM
* ESA Java Stub generator
  * MO XML
  * ESA Top level POM
* MAL and Service APIs
  * MO XML
  * ESA Top level POM
  * ESA Java Stub generator
* Transports and Encodings
  * ESA Top level POM
  * ESA MAL API
* ESA Java MAL Implementation
  * ESA Top level POM
  * ESA MAL API
* ESA Example applications
  * ESA Top level POM
  * ESA Java Stub generator
  * ESA MAL API
  * ESA Java MAL Implementation

By default the transports and Encoding components do not include a dependency on any specific implementation of the MAL API. This is to allow them to be used without issues with other MAL implementations such as that provided by CNES. However it is likely that the ESA MAL API will be used, certainly during compilation or development, so the POMs for these components have a Maven profile already included that adds in the dependency for the ESA MAL API. This profile is called "ESA".

The first time this is executed it may take some time as Maven will download all the required build components from the internet. Following builds should be much quicker.