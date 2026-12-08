
Layer| Name |Function                                       |Data Unit

4 |Transport |End-to-end communication, TCP/UDP             |Segment

3 |Network |IP addressing and routing                       |Packet

2 |Data Link |MAC addresses, switching                      |Frame

1 |Physical |Cables, signals, bits                          |Bits


Device| OSI Layer| Function |Configuration |

Hub | 1 | Sends data to every connected device Device |None

Switch | 2 | Forwards frames using MAC address | VLANs, ports

Multilayer Switch | 2&3 | Switching and routing | VLANS, IP Routing

Router | 3 | Connects different networks | IP address, subnet mask, routes

Hub = broadcasts everything.

Switch = forwards using MAC address table.

Router = forwards using IP address and routing table.

Addresses and Configuration
MAC address: A physical hardware address, usually 48 bits.

Example: 00:1A:2B:3C:4D:5E

OUI: First 3 bytes (00:1A:2B) identifies the manufacturer.

UID: Last 3 bytes (3C:4D:5E) identifies the device interface.

Private IPv4 ranges:
A | 10.0.0.0 – 10.255.255.255

B | 172.16.0.0 – 172.31.255.255

C | 192.168.0.0 – 192.168.255.255

Subnet Masks and VLSM
A subnet mask separates the network portion from the host portion of an IP address.

/24 | 255.255.255.0 | 254

/25 | 255.255.255.128 | 126

/26 | 255.255.255.192 | 62

/27 | 255.255.255.224 | 30

/28 | 255.255.255.240 | 14

/29 | 255.255.255.248 | 6

/30 | 255.255.255.252 | 2

VLAN: Virtual LAN. Separates a physical switch into multiple logical networks.

Access port: Carries traffic for one VLAN.

Trunk port: Carries traffic for multiple VLANs.

VLAN number: Identifies the VLAN.

Protocol | Function

ICMP | Network error reporting and diagnostics; used by ping

ARP | Finds a MAC address using an IPv4 address

DHCP | Automatically assigns IP addresses

HTTP | Transfers web pages

RIPv2 | Dynamic routing protocol using hop count

OSPF | Dynamic routing protocol using link-state information


Term | Meaning

SSID | Wireless network name

Access Point | Allows wireless devices to connect

Channel | Frequency range used by Wi-Fi

WPA2 | Wireless security encryption standard

DHCP | Automatically assigns IP addresses

Command | Function | Example Appearance

ipconfig | Shows basic IP configuration | IPv4, subnet mask, gateway

ipconfig /all | Shows detailed network information |MAC, DHCP, DNS, IP

ping | Tests connectivity | Reply from 192.168.1.1

tracert | Shows the route packets take | ists router hops

nslookup | Looks up DNS information | Domain name and IP

CIA

Confidentiality | Keeps information private

Integrity | Prevents unauthorized changes

Availability | Keeps systems accessible

Firewall | A network security system that monitors and controls incoming and outgoing network traffic based on security rules.

IDS vs. IPS:

IDS: Intrusion Detection System; detects and alerts.

IPS: Intrusion Prevention System; detects and blocks threats.