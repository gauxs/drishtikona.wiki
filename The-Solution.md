Solution type is completely **Software** based.

## Solution Overview
Before understanding process flow below is a brief information about modules:
- **ClientManager**: It sits in users device and is responsible for establishing communication between user and ClientConnector. For more details, refer Appendix A

- **ClientConnector**: It is responsible for maintaining connections with user and pass traffic to zonal overlay routers. It is spawned in Amazon spot EC2 instance. For more details, refer Appendix D

- **ZonalOverlayRouter**: These are application router running BGP and Multicast algorithm. It maintains a routing table with other zonal overlay routers and regional overlay gateway which belong to only that region. For more details, refer Appendix E

- **RegionalOverlayGateway**: Same as ZonalOverlayRouter except that it sits as the next hop for GlobalOverlayRouter. It acts as an entry point of traffic to that region and take part in routing algorithm with ZonalOverlayRouter. For more details, refer Appendix E

- **GlobalOverlayRouter**: Same as ZonalOverlayRouter but runs at a global level supports BGP and multicast routing algorithm. For more details, refer Appendix E

- **Infrastructure**:
  1. Amazon Route-53: A DNS resolver resolving to the nearest running instance based on latency.

  2. Service registry: New instances which comes up as part of auto scaling register to this service. This service in turn inform others of the existence of new instance.

  3. LoadBalancer: Divides loads evenly among instances of the same service.

  4. MemCachedDB: These will be used for storing instance state for use cases like failover. This can also be used as pub/sub mechanism to broadcast configuration messages. For more details, refer Appendix C

### System Overview Diagram
![image-001](https://user-images.githubusercontent.com/5405553/160524767-7bc06ead-e999-49b0-acef-c8fdab3f74f7.jpg)

### Infrastructure Elements Overview
![image-002](https://user-images.githubusercontent.com/5405553/160524858-7a9249a5-ee98-4553-889c-a2d7022fa86c.jpg)

## Process Flow
### Global router initialization
![image-003](https://user-images.githubusercontent.com/5405553/160525018-1f8a5386-c52d-432a-9ba5-b1c8415825a9.jpg)

### Regional GW/Zonal Router Initialization
![image-004](https://user-images.githubusercontent.com/5405553/160525089-0e480f35-1414-450b-8472-8f5e1f0bcacf.jpg)

### ClientConnector Initialization
![image-005](https://user-images.githubusercontent.com/5405553/160525175-6dc738bf-e0a1-46e4-b837-4d573589864d.jpg)

### Meeting: Hosting
![image-006](https://user-images.githubusercontent.com/5405553/160525257-b6a0f9ee-3711-4f51-a896-73468aa57715.jpg)

Consider a scenario where an user in America wants to host a meeting MEETING-1 (represented with green circles). Following sequence of events will be triggered when a meeting is hosted: