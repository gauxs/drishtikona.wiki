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
Client manager wants to connect to nearest Client connector.
- A DNS request is sent to Amazon Route-53 to identify nearest load-balancer for this user.

- Request is sent to load balancer. Load balancer identifies Client connector instance which will serve this request. Load balance will use round-robin to distribute load, we can change the algorithm according to our needs.

- Client connector establishes a connection channel with client manager and starts receiving streaming packets. The packets are sent to nearest zonal router for forwarding.

- Zonal router after receiving the packets looks up in routing table to identify if neighboring zonal router needs this meeting packets. It also then looks up in zonal overlay database to identify if any zonal router supports same meeting id. Regardless, zonal router always forwards a packet it received to regional GW towards global overlay router. This zonal router marks itself as **supporting meeting-1** and publishes this info into **zonal overlay database**.

- Regional routers are always connected with global overlay router and forwards this packet to global overlay router. This regional GW marks itself as **supporting meeting-1** and publishes this info into **zonal overlay database**.

- Global overlay router after receiving the packets looks up in local routing table and global overlay database for any global router supporting this meeting ID. As shown none of the router supports this meeting id hence these packets gets dropped by global overlay router. This global overlay router marks itself as **supporting meeting-1** and publishes this info into **global overlay database**.

### Meeting: Join Scenario - I
![image-007](https://user-images.githubusercontent.com/5405553/160525809-cd040549-236c-4def-8c1d-0f9df62a4ceb.jpg)

Continuing from Meeting: Hosting process flow, consider a user in India wants to join Meeting-1. Following set of events will occur:
- Client manager wants to connect to nearest Client connector.

- A DNS request is sent to Amazon Route-53 to identify nearest load-balancer for this user.

- Request is sent to load balancer. Load balancer identifies Client connector instance which will serve this request. Load balance will use round-robin to distribute load, we can change the algorithm according to our needs.

- Client connector establishes a connection channel with client manager and starts receiving streaming packets. The packets are sent to nearest zonal router for forwarding.

- Zonal router after receiving the packets looks up in routing table to identify if neighboring zonal router needs this meeting packets. It also then looks up in zonal overlay database to identify if any zonal router supports same meeting id. Regardless, zonal router always forwards a packet it received to regional GW towards global overlay router. This zonal router marks itself as supporting meeting-1 and publishes this info into zonal overlay database.

- Regional routers are always connected with global overlay router and forwards this packet to global overlay router. This regional GW marks itself as supporting meeting-1 and publishes this info into zonal overlay database.

- Global overlay router after receiving the packets looks up in local routing table and global overlay database for any global router supporting this meeting ID. As shown America global router supports Meeting-1 hence India global router will look in its routing table to decide which neighbor to transfer this traffic. This neighbor will be decided using All pair shortest algorithm. In this case the destination is direct neighbor. India global overlay router marks itself as supporting meeting-1 and publishes this info into global overlay database.

- As India global router publishes that it supports Meeting-1 America global router starts forwarding Meeting-1 packets it was receiving from its regional gateway.

- Steps 9, 10, 11, 12 depicts the packets being received by American host from participant of Indian user.
- Steps 6, 5, 4, 3, 1 depicts the packets being received by Indian participant from American host.

### Meeting: Join Scenario - II
![image-008](https://user-images.githubusercontent.com/5405553/160526133-bfdbd73a-95db-4be0-a5d1-74d263d14e77.jpg)

Continuing from Meeting: Joining Scenario 1 process flow, consider a user in Europe wants to join Meeting-1. Following set of events will occur:
- Steps 1,2, 3, 4, 5 and 6 are same as the previous flows.
- When packet reaches Europe global router it looks up in Global Overlay Database and finds multiple global router providing Meeting-1 packets. At this point Europe global router can pick the nearest(least latency) global router providing Meeting-1 packets. But Europe global router will forward a copy of each packet(from European user) to both America and India global router.

**NOTE:** This can be improved by using a multicast convergence algorithm explained later.

### Process Flow - Router Forwarding
![image-009](https://user-images.githubusercontent.com/5405553/160526291-ecace37e-1239-4516-8b56-8c85c09fd28c.jpg)

## Key Technologies
Below are the technologies which will be used in our solution:
- Cloud Infrastructure Provider: Amazon Web Services

- Third Party Cloud Technologies: AWS Route-53

- Load Balancer: Nginx Load Balancer

- DataBase: SQL, Redis, DynamoDB

- Protocols: TCP, UDP, SRT, HTTP/HTTPs, iBGP

- Containers: MPEGTS

- Algorithm: AES-CTR (Encryption), H.264 & G.722 (Codec)

## Solution Capabilities and Features & Specifications
It is responsive solution. It will provide following user perspective features:
- Accessible from anywhere on any device

- Provides end to end secure communication

- One to one and Group meeting support

- Support both Audio and Video options

- Support audio/video recording, screen/file sharing and closed captioning with multilingualism

- Support for both browser and app based interface

- Support for sign-in and non-sign-in options to join a conference

- Support advanced scheduling of the meeting

- Provide message chat with one to one and group communication

- Provide both High/low definition video resolutions and audio quality

- Capability to host multiple concurrent conferences with multiple participants in each conference

## Interoperability with existing technologies
Yes, our solution will use existing market technologies for fast productivity, better secu-
rity and to avoid errors. Our service will host on third party vendor’s cloud infrastruc-
ture.

## Scalability
Our solution is highly scalable. Our solution is based on horizontal scaling. We are using load balancer to handle high volume of traffic.
1. Increment in number of Users:
   1. Load Balancer resides in between ClientManger and ClientConnector module.
   2. Increasing the user’s request, Load Balancer will redirect the request to the off loaded ClientConnector instance.
   3. According to the need, we can spawn/kill any number of ClientConnector modules.

2. Enlargement of regions/zones:
   1. In between OverlayRouter and ClientConnector module, there are load balancer to handle high traffic.

## Resource Requirement & Management
- We will use medium AWS EC2 instance for global overlay routers.
- We will use small AWS EC2 instance for regional GW/zonal routers.
- We will use AWS EC2 spot instance for client connector.

## Platform Dependence
Our solution is independent to any platform. It will support all existing Operating Systems (Android, iOS, Linux, Window, macOS).

## Risk Mitigated/Reduced
- User Authentication via OAUTH tokens
- Each Meeting is password protected to avoid spurious entity
- Every packet has end to end AES-CTR encryption to avoid any malicious attack in between.
- Deployed Overlay Router cloud instance follows standard security deployment protocol