Ethernet:
 * Checks to see if the line is clear
 * Else, back off for a random amount of time and resend
 * If two computers send at the same time, a collision will occur

Ethernet Frame Format: The way the packet is organized
 * Header:
    * 6 Byte destination address
    * 6 Byte source address
    * 2 Byte type field
 * 46-1500 Bytes of payload
 * 4-byte CRC

Type Field
 * Allows a given computer to have multiple protocol operating simultaneously
 * Indicates which protocol to send to next
 * Most common EtherTypes:
    * 0x0800 IPV4
    * 0x86DD IPV6
    * 0x0806 ARP

---

OUI (Organization Unit Identifier)
 * First 24 bits of a MAC address
 * Show device vendor
 * IEEE assigns OUIs to vendors
 * https://www.wireshark.org/tools/oui-lookup.html
 * Second 24 bits is unique serial ID assigned by manufacturer