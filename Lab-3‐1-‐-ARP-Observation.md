in this lab all we did was  clear Arp cache with a command, then check the default gateway, and opened Wireshark, then started a capture, reopen the terminal and ping a system not in the cache, after stop that, and analysis the ARP packers, so check the source, and dentation mac, check Arp reply packet the mac address for our default gateway, then check the message sent in the Arp request, and the reply. Once we are done with that we move on to ping another student, figure a display filter, and draw a sequence of the Arp request and response from the neighbor, lastly we stop the curet capture and start a new one, dump the arc, and repeat the capture and ping, but with google public DNS server. overall we used wireshark to check what are computers do to message another device, or server and how that process happens.


that we can filter the protocols in Wireshark to help out.


Just where the location of the message was sent, and where the reply of the message was in Wireshark

use the command arp -d to clear it and if that does not work then use sudo ip -s -s neigh flush all