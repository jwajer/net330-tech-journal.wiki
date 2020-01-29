# Trunk and Access Ports
An access port is for end-devices.  They can only be assigned to a single VLAN.

Configuring an access port
* Config terminal
* Config interface port_name-number
* Switchport mode access
* Switchport access vlan vlan_id

A trunk port can carry multiple VLANs and are used to connect switches.  Allows for VLANs to be stretched across multiple switches.  Trunk ports tag the packets with a VLAN ID and the VLAN ID must be consistent across each device.

Configuring a trunk port
* Config terminal
* Config interface port_name-number
* Switchport mode trunk
* Switchport trunk allowed vlan vlan_range