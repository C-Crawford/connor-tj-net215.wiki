Protocol Suites and Layering Models
 * A Protocol Suite is a set of protocols designed to work together
    * Closely matches the structure of a particular protocol suite
    * TCP/IP Model is a protocol model, describes the functions that occur at each layer of the protocol
    * Benefits:
      * Assist in protocol design
      * Fosters competition because products from different vendors can work together
      * Prevents tech changes from affecting layers above and below
      * Provides a common language to describe networking functions and capabilities
 * A Layering Model is an abstraction that separates protocol based on function
 * Reference Model

---

TCP/IP
 * Application
 * Transport
 * Internet

     _[Sometimes combined into one layer]_
 * Network Interface
 * Physical

---

Packet Headers: As data gets passed down through layers, it gets encapsulated / wrapped with headers that contain metadata
* Ex: (Ethernet (IP (TCP (HTTP (Data)))))
* The Physical layer doesn't typically add headers
* Network Interface specifies communication details / protocols to access underlying medium