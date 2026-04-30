# Notes

## Network Devices

- **Repeaters** regenerate signals which allows communications across greater distances
- **Hubs** are multi-port repeaters
    - allows connection of multiple devices -- facilitates scaling communication between additional hosts
    - BUT one caveat is that everyone receives everyone else's data
- **Bridges** sit between hub-connected hosts
    - bridges only have two ports
    - bridges learn which hosts are on each side so they control the flow of packets from one side to another
        - can allow packets to go through or contain them to one side
- **Switches** are a combination of hubs and bridges
    - multiple ports
    - learns which hosts are on each port
    - facilitates communication *within* a network which means a host can talk to any number of other hosts a.k.a "switching"
- **Router** facilitates communication *between* networks a.k.a "routing"
    - provides traffic control points between networks (security, filtering, redirecting)
    - learns which networks they are attached to which are known as **routes**
    - routes are stored in a **routing table** which contains all networks a router knows about
    - routers have IP addresses in the networks they are attached to a.k.a. **gateways**
    - gateways are each host's way out of their local network
        - e.g. 
            - Host IP address: 172.16.20.33
            - Default Gateway: 172.16.20.1
    - creates the hierarchy in networks and the entire Internet 
        - if a host within one network wants to send data to a host in another faraway network, the data is passed around from router to router until it reaches the destination
    
## OSI Model

- rules for networking are divided into seven layers:
    <ol reversed>
        <li>Application</li>
        <li>Presentation</li>
        <li>Session</li>
        <li>Transport</li>
        <li>Network</li>
        <li>Data Link</li>
        <li>Physical</li>
    </ol>
    
### Layer 1 - Physical

- transporting bits between hosts
- L1 technologies:
    - cables (ethernet, fiber, etc.)
    - Wi-Fi
    - repeaters, hubs

### Layer 2 - Data Link

- interacts with the wire (physical layer)
- L2 technologies:
    - NIC - Network Interface Cards / Wi-Fi Access Cards
    - Switch
- exists to take bits from one NIC to another (hop to hop)
- **MAC addresses** - addressing scheme
    - 48 bits, represented as 12 hex digits
    - e.g. 94-65-9C-3B-8A-E5 / 94:65:9C:3B:8A:E5 / 9465.9C3B.8AE5
    - every NIC has a unique MAC address
    - often communication between hosts require multiple hops from router to router
        - routers are connected to a wire using NICs which have their own MAC addresses

### Layer 3 - Network

- exists to serve end-to-end delivery
- **IP addresses** - addressing scheme
    - 32 bits, represented as 4 octets, each 0-255
    - L3 technologies (anything with an IP):
        - routers
        - hosts
- Both L2 and L3 work together to move data across the Internet 
    - when data travels, it has an L3 header which contains source IP and destination IP
    - L2 header is set to get from the host NIC to the router and keeps changing as it hops around
- **ARP** or **Address Resolution Protocol** links a L3 address to a L2 address