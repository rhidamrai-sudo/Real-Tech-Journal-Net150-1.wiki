Add an entry for configuring OSPFv2 on Cisco

first go into the router then enable it, once there enter config mode, adn type router ospf 1 to enter the router config mode, then add the networkds that are directly connect to the router, so the network that it is on liek this 192.168.0.0, then the /mark amount, then area 0(what ever the network it is on), and the network of the router like network 10.10.0.0( what ever the router is follwed by what ever the / mark amount is like 0.0.0.0( in a range of 255), once that is done you can check the neighbor's that are close by with exiting untill the screen that enable was one then type show ip route ospf, and check 
the information to confirm that it is correct.

Include any troubleshooting steps you had to take

Make sure that when searching for the OSPF cost, you look for the second number after the slash/mark.