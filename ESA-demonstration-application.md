The demonstration consists of two applications, a service provider and consumer. The demonstration implements a very basic version of the Parameter service. The basic deployment is:
* A single Parameter provider
* Multiple client consumers

The provider application presents the following user interface:

![](https://rawgithub.com/esa/CCSDS_MO/master/ESA_Example_Provider.png)

It publishes parameter updates to a configurable number of 16bit signed integers at a configurable rate. Consumers register interest in the set and receive updates as they are sent.

The provider application allows the user sets the pool size (how many parameters are updated), the block size (updates are sent in blocks of this many) and the rate.
The client consumer application subscribes for parameter updates and displays them in a simple grid display. It also shows the average latency delay for the last update.

Multiple instances of this application can be run:

![](https://rawgithub.com/esa/CCSDS_MO/master/ESA_Example_Consumer.png)

The use of the CCSDS Java MAL API allows swapping of Transports without modification of code. Two primary types of transports are possible:
* Point to Point (PTP)
  * MAL layer in Provider is responsible for managing the subscription of the Consumers (internal Broker)
  * May still use an external broker for message routing
* Pub/Sub (PS)
  * MAL layer in Provider delegates management of the subscription of the Consumers to the Transport
  * Publish operation sends individual parameter updates to transport ‘Topics’
  * External Transport specific broker is responsible for routing the required updates to the correct Consumers

It should be noted that RMI is a PTP transport.