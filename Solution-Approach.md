## Overview
To understand the approach let’s consider the diagram. We have two Global overlay router one each in India and America. These two global routers are connected via undersea cable. Then we have Zonal overlay routers representing a zone in the country, all zonal overlay router traffic goes out to global routers via regional overlay gateway. As we know that latency in ideal conditions is high between continents compared to regions.

<img src="https://user-images.githubusercontent.com/5405553/160522527-7584f872-bf35-4fdc-bb30-3fbb4e79af66.png" width="1000" height="700">


Let’s consider an example where a meeting(Meeting A) is happening whose partic- ipants are in India and America, 50 in both in total 100 participants. Each of the participants are connected to nearest zonal overlay router. When meeting occurs every participants video frames/packets must reach every other participants. So for Meeting A, a single video frame from 1 participant will have 99 destination and this will be true for each participant.

Assumptions:
• 1 packet = 1 video frame.
• Streaming rate = 1 video frame/second

**[Traditional Approach]** When meeting occurs every participants video frames/packets must reach every other participants. So for Meeting A, a single video frame from 1 participant will have 99 destination and this will be true for each participant. Now consider this:
- Total packet generated/second = packet to be transferred to other participants * total number of participants = 99 * 100 = 9,900 packets/second

- Total packets crossing sea link/second = packets transferred from India to America + packets transferred from America to India = 50 * 50 + 50 * 50 = 5,000 packets/second

- Total packets in region/second = regional packets transferred in India + regional packets transferred in America = 49 * 50 + 49 * 50 = 4,900 packets/second

**[Our Approach]** We can clearly notice **redundancy here**, a packet from a participant of America should not be sent 50 times(1 for each participant in India), instead only 1 copy should be sent which then could be copied and transmitted at regional routers. Let’s see how above calculations changes:
- Total packet generated/second = packet to be transferred to other participants * total number of participants = 99 * 100 = 9,900 packets/second
- Total packets crossing sea link/second = packets transferred from India to America + packets transferred from America to India = 1 * 50 + 1 * 50 = 100 packets/second
- Total packets in region/second = regional packets transferred in India + regional packets transferred in America = 49 * 50 + 49 * 50 = 4,900 packets/second 

**Total packet avoided on sea link using our approach** = 4900 packets/second = 4900 * 60 * 60 = 17640000 packets/HR.

We can clearly see that the number of packets crossing the sea link are reduced by 50X and this is the core concept of the project which will save bandwidth, compute and store, thus cost.

**NOTE:** The routers Global/Regional overlay router are **NOT** hardware but instead applications running on cloud. In the next sections the complete architecture with each component is explained in detail.

## Innovation Focus
Our focus is at two places i.e.
- Applying existing technologies and concepts

- **Development of new technologies:** We will need to develop a Multicast convergence algorithm to determine minimum cost of transferring packets where cost increases when a packet is copied for multiple destination. This algorithm should determine the nearest point to the ”cluster of destination” where a packet destined for this cluster can be copied, thus minimizing bandwidth usage.