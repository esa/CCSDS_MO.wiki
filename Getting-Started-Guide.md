Getting started with any new technology can often be quite daunting. One of the best ways is with a quick and simple code example. ESA provides a simple example of an MO service consumer and provider under open source that allows anyone to get started quickly.

The ESA MO demonstrator illustrates the basics of an MO based system, containing:
* A simple MO based service specification in MO XML
* A simple, graphical, service provider
* A simple, graphical, service consumer

## Building the demonstrator
The demonstrator can be quickly built using the following three steps (although it does require Java and [Maven](http://maven.apache.org/) to be already installed):

1. Grab a copy of the source code from GitHub:
  * Either by [cloning](CCSDS_MO_APPS.git) directly with git
  * Or by [downloading](https://github.com/esa/CCSDS_MO_APPS/archive/master.zip) a zip file of the code 

2. Building the demonstrator:
  * Change into the CCSDS_MAL_DEMO directory
  * Compile using [Maven](http://maven.apache.org/)

3. Run the applications:
  * Start the provider (runProvider.bat)
  * Start the consumer (runConsumer1.bat)

##Running the demonstrator
The demonstrator defines a simple, parameter like, service which contains a single publish/subscribe operation. The demo provider publishes updates to the simple parameter information and the consumer subscribes for those updates and displays them. 

The provider, initially, does not publish any information until directed to do so using the "Publisher" menu:
![](https://rawgithub.com/esa/CCSDS_MO/master/ESA_Example_Provider.png)

The number of parameter values sent is controlled by the "Pool size" field on the display, the number of parameter values in each update is controlled by the "Block size" field, and the time between updates is controlled by the "Update rate" slider.

For example, if the parameter pool size is 100 and the block size is 25 then each generation cycle 4 lots of 25 parameters (100/25) would be sent.

The consumer subscribes for these updates using the "Consumer" menu:
![](https://rawgithub.com/esa/CCSDS_MO/master/ESA_Example_Consumer.png)

Specifically the "Register" sub-menu and the "Deregister" menu item.

More information concerning the ESA demonstration application can be found [here](ESA demonstration application)