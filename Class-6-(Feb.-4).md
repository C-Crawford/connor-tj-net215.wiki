Function of Layer 3
 * Delivering messages between devices, including different networks

IP
 * Addressing
 * Routing / Indirect Delivery
 * Fragmentation / Reassembly
    * Layers 1 / 2 have limits on frame size
    * IP can **fragment** IP datagrams into pieces
    * The receiver can use **reassembly** to re-create the whole datagram

Time To Live (TTL)
 * Set when datagram is created
 * Max 255
 * Each hop subtracts 1, if it gets to 0 the router discards the packet
 * Prevents packets from roaming forever on the network

Internet Control Messaging Protocol (ICMP)
 * Two message types:
    * Obtaining Information
      * Ping
      * Echo request / reply
      * etc.
    * Reporting Errors
      * Time Exceeded (Type 11)
      * Destination Unreachable (Type 3)
      * etc.