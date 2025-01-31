MAC Spoofing
 * MAC addresses are meant to be unique, but they're easily changeable and usually not verified

ARP Spoofing
 * A malicious actor sends malicious ARP packets through a network, which allows an attacker's machine to impersonate a legitimate machine
 * The attacker's device will then receive all data meant for the legit device
 * Does NOT change the attacker's MAC, just convinces victim(s) that their MAC is the legit device's MAC
 * Gratuitous ARP
    * An ARP response that was never requested
    * An attacker will sent multiple gratuitous ARP packets, which will drown out the legit ARP packets
 * Denial-Of-Service Attacks
   * Linking multiple IP addresses to a single MAC, redirecting all traffic to one device, causing issues

Protecting against ARP Spoofing
 * Linking MACs to physical ports
 * Dynamic ARP Inspection (DAI)
    * When enabled, the switch drops packets if the sender's IP and MAC do not match a combo in its database