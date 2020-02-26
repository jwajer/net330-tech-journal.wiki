Dynamic NAT translations are made IP to IP, so the same amount of public IPs are needed as private IPs.  PAT is necessary if you only have a small number of public IPs, but quite a lot of private IPs.  Steps to configure PAT are detailed below using a hypothetical network, in which Router 1 will be the NAT device.

Configuring Routing and Interfaces

Router 1 (NAT Router)
1. enable
2. config t
3. hostname R1
4. interface fastethernet 0/0
5. ip address 10.0.0.1 255.255.255.0
6. no shut
7. exit
8. interface serial 0/0/0
9. ip address 30.0.0.1 255.0.0.0
10. no shut
11. exit

Router 2
1. enable
2. config t
3. hostname R2
4. interface fastethernet 0/0
5. ip address 20.0.0.1 255.255.255.0
6. no shut
7. exit
8. interface serial 0/0/0
9. ip address 30.0.0.2 255.0.0.0
10. bandwidth 64
11. no shut
12. exit

3. On Router 1, set the Default Route to Router 2 by typing ip route 0.0.0.0 0.0.0.0 30.0.0.2
At this point, there should be no activity between the networks, and ping will fail.

Configuring PAT on Router 1
1. On R1, type in interface fastEthernet 0/0
2. ip nat inside
3. exit
4. interface serial 0/0/0
5. ip nat outside
6. exit
7. ip nat pool test 30.0.0.100 30.0.0.110 netmask 255.0.0.0
8. access-list 1 permit 10.0.0.0 0.0.0.255
9. ip nat inside source list 1 pool test overload

The above configuration steps define inside and outside interfaces for NAT as well as create an Address Pool called "test" for the Public IPs that private IPs in the 10.0.0.0/24 network are able to use/  The access list determines who is able to use the public IPs and the last step says that access-list 1 can be translated into the PAT IP in the test pool when going from inside to outside.  Overload states that the IP can be used by up to 64000 clients.

PAT should be working at this point and you should be able to connect to servers from multiple clients.  You can verify if PAT is working by typing in the command ip nat translations to see how TCP ports are used to track connections.