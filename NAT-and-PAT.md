Dynamic NAT translations are made IP to IP, so the same amount of public IPs are needed as private IPs.  PAT is necessary if you only have a small number of public IPs, but quite a lot of private IPs.  Steps to configure PAT are detailed below using a hypothetical network, in which Router 1 will be the NAT device.

Configuring Routing and Interfaces
1. On Router 1, configure FastEthernet 0/0 with 10.0.0.1/24 and Serial 0/0/0 with 30.0.0.1/8
2. On Router 2, configure FastEthernet 0/0 with 20.0.0.1/24 and Serial 0/0/0 with 30.0.0.2/8
3. On Router 1, set the Default Route to Router 2 by typing ip route 0.0.0.0 0.0.0.0 30.0.0.2
At this point, there should be no activity between the networks, and ping will fail.

Configuring PAT on Router 1
1.