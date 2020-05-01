# Packet Tracer Basics
The majority of the work that we have done so far has been in Cisco Packet Tracer, which involves configuring Cisco routers in a virtual environment that simulates a real environment.

Packet Tracer allows you to configure either through a GUI or through a command line style interface.  There are two configs for Cisco routers, the startup-config (the last config file saved) and running-config (the current running config file).  To save a running-config, run the command copy running-config startup-config, or copy run start.

There are multiple command modes for Cisco routers, which are explained below.
* User exec mode: Basic monitoring and status commands (router>)
* Privileged exec mode: Administrative access, similar to root (router>#).  Enter enable to enter this mode
* Global config mode: Device-wide configuration, ((config)#).  Enter configure terminal to enter this mode.
* Interface config mode: Configure interface settings; ((config-if)#).  Enter the interface command with a specific interface to enter this mode.

## Topics
* [[VLANs]]
* [[Trunk and Access Ports]]
* [[DHCP]]
* [[Static NAT]]
* [[NAT and PAT]]
* [[OSPF]]
* [[BGP]]