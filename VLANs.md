# VLANs
A VLAN is a virtual LAN that allows a group of one or more devices on one or more networks to communicate as if they were on the same network.  VLANs are based on logical connections instead of physical connections, which make them extremely flexible.

To use VLANs in Cisco Packet Tracer, you have to first add them to the VLAN database of a switch, allowing ports on the switch to be configured to use the requested VLAN.  To configure multiple ports at a time to the same VLAN, use the below commands.
(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)

Then you are able to assign a given PC to a VLAN.