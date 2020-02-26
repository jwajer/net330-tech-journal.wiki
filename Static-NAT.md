Setting up Static NAT is fairly straightforward, and will be explained with a hypothetical network.  A web server has a Private IP address of 10.10.10.1 and the goal is to masquerade the source IP to show a public IP address of 50.50.50.50 for the server.  To do this, NAT will need to be configured on the private network border router to translate the private address to a public address.  Detailed below are the steps to configuring routers with Static NAT in Cisco Packet tracer.

Router 1 (Border Router)
1. enable
2. config t
3. hostname R1
4. interface fastethernet 0/0
5. ip address 10.10.10.10 255.0.0.0
6. no shut
7. exit
8. interface serial 0/0/0
9. ip address 20.20.20.20 255.0.0.0
9. no shut
10. exit

Router 2 (External Router)
1. enable
2. config t
3. hostname R2
4. interface fastethernet 0/0
5. ip address 30.30.30.30 255.0.0.0
6. no shut
7. exit
8. interface serial 0/0/0
9. ip address 20.20.20.30 255.0.0.0
10. bandwidth 64
11. no shut
12. exit

Setting up Routing to allow the networks to talk to each other is configured using the steps detailed below.
1. On R1, type in config mode: ip route 30.0.0.0 255.0.0.0 20.20.20.30
2. On R2, type in config mode ip route 50.0.0.0 255.0.0.0 20.20.20.20

Ping at this point between the networks should fail as Static NAT needs to be configured on Router 1, steps for which are detailed below.
1. On R1, type in interface fastEthernet 0/0
2. ip nat inside
3. exit
4. interface serial 0/0/0
5. ip nat outside
6. exit
7. ip nat inside source static 10.10.10.1 50.50.50.50

At this point, pinging the web server and accessing the web server via its NAT address should work