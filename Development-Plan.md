Development Plan
Development will be following the MQTT specification which can be found [here](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html).  The specification will be used to develop a series of classes that enforce the structure and encoding/decoding behavior of the individual packets.  The majority of these classes should end up in the MQTTLib.Protocol namespace. 

Once the structure of the specification is defined (the packets) development will proceed to defining the behavior.  Behavior will be defined in client and server classes.  These classes should end up in the MQTTLib namespace and should ultimately be the ones used when accessing this library.

Control Packets
* CONNECT - Complete
* CONNACK - Complete
* PUBLISH - In development
* PUBACK
* PUBREC
* PUBREL
* PUBCOMP
* SUBSCRIBE
* SUBACK
* UNSUBSCRIBE
* UNSUBACK
* PINGREQ
* PINGRESP
* DISCONNECT

