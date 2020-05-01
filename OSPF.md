OSPF, or Open Shortest Path First, is a type of IGP, or an Interior Gateway Protocol.  OSPF doesn't use a transport protocol like TCP or UDP to function, instead it uses its own layer 4 protocol.  It uses "area" to determine which routers listen and talk to each other, the number of which can vary greatly based upon environment.  In order to configure an OSPF on a Cisco router in Packet Tracer, please follow the steps below.

* In config mode, router ospf instance_number (usually just 1)
* In config-router mode, network 192.168.3.0 0.0.0.255 area 0 (uses wildcard mask, so inverse of netmask)