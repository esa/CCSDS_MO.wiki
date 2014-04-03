A transport adapter is responsible for two things, encoding/decoding messages from the Java objects in memory to the on-the-wire representation, and for transporting that encoded message to the destination application.

The ESA transport adapter is split into three main components, the first is a generic MAL transport framework, the second is an extension of that for the Java RMI protocol, and the third is the encoder/decoder to use:

![](https://rawgithub.com/esa/CCSDS_MO/master/ESA_Example_Transport.png)

Two encoder/decoders are supplied, the first is a simple string based encoder, the second is a fast and efficient binary encoder.

The RMI transport examines the following Java system property to determine which encoder to use:

`org.ccsds.moims.mo.mal.encoding.protocol.rmi`

This must be set to the class name of the class that extends the base encoding factory class, namely:

`esa.mo.mal.encoder.string.StringStreamFactory`

for the string encoder. And:

`esa.mo.mal.encoder.binary.BinaryStreamFactory`

for the binary encoder.
