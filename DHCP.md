DHCP can be setup in Packet Tracer just like in a real environment.  It isn't too difficult to setup, and here I'll walk through on how to setup DHCP on a server in Packet Tracer.

1. Place a generic server in your Packet Tracer environment and assign it an IP
2. Go to Services and enable DHCP
3. Change the Start Address of serverPool to 100 in the last octet
    * NOTE: serverPool can't be removed and will be used for VLAN 1
4. Create a pool for each VLAN
    * Default gateway is router address for that VLAN
    * Leave DNS as 0.0.0.0
    * Set the last octet of the Start IP address as a multiple of 10
    * Ensure max users and subnet mask are accurate
    * Leave everything else as default
5. Follow the below steps to get DHCP broadcast from user VLANs to the DHCP server
    * On router, type config t, interface vlan x
    * ip helper-address DHCP-IP
    * This will need to be repeated for each VLAN

At this point, all devices properly configured with VLANs should be able to receive a DHCP address from the DHCP server and should be able to ping each other.