During the course of our class, we were at one point tasked with designing a campus network using Ubiquiti networking products while live booting into Kali.  The steps to do all of this are laid out below.

Live Boot into Kali
1. Plug in a Kali bootable USB to computer and restart it
2. Mash F8 to get to the BIOS and go to the boot menu
3. Select "Vendor Product Co..." non-UEFI from the list, then boot into Kali Live
4. Setup network address to use for the lab

Log into Ubiquiti Router
1. In web browser, navigate to 192.168.1.1
2. Default user and passwords for us were ubnt
3. Interfaces are configured through the Dashboard on the Edge Router

Configuring DHCP
1. On Edge Router, go to Services-DHCP and add a DHCP server using the local network
2. Connect a machine to the right port on the Edge router, and it should get an IP address