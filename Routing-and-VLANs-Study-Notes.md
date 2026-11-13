
1. Broadcast Domains and the Need for Routing
A broadcast domain is a network area where devices can receive each other's broadcast messages. Routers separate broadcast domains because they do not forward broadcasts by default. Routing is needed to allow devices on different networks to communicate with each other.
2. Difference Between Switching and Routing Tables
A switching table (MAC address table) keeps track of MAC addresses and the ports devices are connected to. A routing table keeps track of different networks and determines the best path for sending data between them. Switching works mainly at Layer 2, while routing works at Layer 3.
3. Contents of a Routing Table
A routing table contains destination networks, subnet masks or prefix lengths, next-hop addresses, outgoing interfaces, and metrics. This information helps a router decide where to send packets to reach their destination.
4. Static vs. Dynamic Routing
Static routing is when an administrator manually enters routes into a router. Dynamic routing allows routers to automatically learn and update routes using routing protocols. Static routing requires more manual work, while dynamic routing adjusts to network changes.
5. General Configuration Steps for Static Routing
To configure static routing, an administrator identifies the destination network, subnet mask, and next-hop address or outgoing interface. They then enter the route into the router and verify that the router can reach the destination network.
6. Benefits of Dynamic Routing
Dynamic routing automatically learns routes, updates routing tables when network changes occur, and can find alternate paths if a connection fails. It reduces the amount of manual configuration needed in larger networks.
7. Routing Protocols as a Protocol
A routing protocol allows routers to communicate with each other and share information about available networks. Routers use this information to determine the best paths for forwarding packets.
8. IGP vs. EGP
IGP (Interior Gateway Protocol) is used to exchange routing information within one organization or autonomous system. EGP (Exterior Gateway Protocol) is used to exchange routing information between different autonomous systems, such as different internet service providers. BGP is the main example of an EGP.
9. Distance Vector vs. Link State
Distance Vector routing chooses paths based on information shared by neighboring routers, such as distance and direction. Link State routing shares information about network connections so routers can build a map of the network and calculate the shortest paths.
10. RIPv2 General Description of How It Works
RIPv2 (Routing Information Protocol version 2) is a distance vector routing protocol that uses hop count to determine the best route. It supports a maximum of 15 hops, with 16 meaning the destination is unreachable. Routers share routing updates every 30 seconds.
11. RIPv2 General Description of How to Configure
To configure RIPv2, an administrator enables the RIP routing process, selects RIPv2, disables automatic summarization, and identifies the networks that should be advertised. The router then shares routing information with neighboring routers.
12. OSPF General Description of How It Works
OSPF (Open Shortest Path First) is a link-state routing protocol that finds the shortest path using cost, which is generally based on bandwidth. Routers share link-state information, build a map of the network, and use the SPF algorithm to calculate the best routes.
13. OSPF General Description of How to Configure
To configure OSPF, an administrator starts the OSPF process, assigns a process ID, identifies the networks to advertise, and assigns them to the correct areas. Routers then discover neighbors and exchange routing information.
14. Definition of VLAN
A VLAN (Virtual Local Area Network) is a logical grouping of devices on a network, even if they are physically connected to different switches. VLANs separate devices into different broadcast domains.
15. Benefits of VLANs
VLANs improve network security, reduce unnecessary broadcast traffic, organize devices, and make networks easier to manage. They allow administrators to separate departments without needing separate physical switches.
16. VLANs and Layer 3
VLANs operate at Layer 2, but devices in different VLANs need Layer 3 routing to communicate with each other. A router or Layer 3 switch is needed to route traffic between VLANs. This is called inter-VLAN routing.
17. Access vs. Trunk Ports
An access port carries traffic for one VLAN and is typically used to connect end devices like computers and printers. A trunk port carries traffic for multiple VLANs and is commonly used to connect switches. Trunk ports use VLAN tags, usually IEEE 802.1Q, to identify which VLAN each frame belongs to.
