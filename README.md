# JATAU-RescueSwarm

**Autonomous Drone-Based Disaster Response System**

JATAU-RescueSwarm is a two-drone system for finding and supplying people stranded by a flood. A light Scout searches up to 10 hectares, detects people with a YOLO model running on board, and geotags each one. A heavy-lift Delivery drone flies to the confirmed positions, checks each person again from above and releases a relief kit. The drones and the ground station share their own radio network, so one operator can run the mission with no mobile signal or internet.

We are building it for the RescueSwarm problem statement of NIDAR 2026-27. The source code stays private during the competition.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/drones-still.webp">
  <img src="images/drones.webp" alt="The two drones side by side at the same scale, propellers turning. On the left the Scout, a small six-rotor drone with tall landing legs. On the right the Delivery drone, about twice as wide, with a rack of orange relief kits under its body." width="100%">
</picture>

| | Scout | Delivery |
|---|---|---|
| Role | Search, detect, geotag | Re-check, deliver, support the search |
| Airframe | 550 mm carbon-fibre hexacopter | 1.4 m carbon-fibre hexacopter |
| Take-off weight | 3.3 kg | About 20.6 kg with ten kits |
| Thrust-to-weight | 2.2 | About 3.3 |
| Payload | None | Ten 200 g kits, one servo per slot |
| Sensing | Camera, downward LiDAR, GNSS | Tilting camera, downward LiDAR, GNSS |

<sub>Weights and thrust ratios are design estimates.</sub>

## System description

### Architecture

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/system-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/system-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/system-dark.svg">
  <img src="images/system-light.svg" alt="Diagram. Each drone has a camera, a Raspberry Pi and a flight controller, and the Delivery drone also has a ten-slot kit rack. Both share a mesh radio network with the ground, where there is a mission console, a ground station and a safety pilot with a separate transmitter." width="100%">
</picture>

Detection and mission planning run on each drone's Raspberry Pi, and ArduPilot handles flight control. Images are processed on board. The network carries survivor positions, telemetry, commands and a low-bandwidth video preview.

### How a mission runs

1. The operator loads the search boundary and priority zones, then presses Start.
2. The Scout takes off and flies the highest-scoring search lane first.
3. Repeated detections and three position fixes that agree turn a sighting into a geotag.
4. The Delivery drone orders the confirmed positions to keep the total waiting time as low as possible.
5. The Delivery drone re-checks each person from overhead, then releases one kit.
6. Both drones come back when the area is covered, the battery reaches its reserve or the 30-minute limit is near.

The operator can abort or recall both drones at any point.

### Detection and geotagging

Both drones use YOLO26n, a compact Ultralytics model. We retrained it on 12,843 image tiles from the SARD search-and-rescue set and VisDrone aerial footage, with separate labels for lying and upright people. A tracker follows each person between frames. The geotag is computed from the person's position in the image, the drone's attitude and its LiDAR height.

| Measurement | Result |
|---|---|
| mAP50, SARD test images | 0.94 |
| mAP50, SARD and VisDrone combined | 0.81 |
| Detector speed on a Raspberry Pi 5 | About 30 frames per second |
| Model size | 9.3 MB |

<sub>480 px input. Speed is a bench measurement of the detector alone, without camera, tracking or geotagging.</sub>

Small upright people in crowded scenes are still the hardest case. The next training run adds more of that footage.

### How the search decides where to look

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/search-still.webp">
  <img src="images/search.webp" alt="3D animation of a simulated search. Each column is a patch of ground and its height is the chance that someone is still there. Columns sink as the drones search them and rise around each person found. The run ends with six people found and six kits delivered in 11.2 minutes." width="100%">
</picture>

The planner is based on Wolf Pack search, with full-coverage lanes in place of random movement. Each lane is scored by how much unsearched priority it holds and how long it takes to reach, and the best lane is flown next.

In the animation, column height is the chance that someone is still in that patch. A patch drops once a camera has covered it. The patches around a new find rise, because flood survivors tend to gather on the same roofs and high ground. This example is a smaller test with six people.

### Route planning and delivery order

A modified Dijkstra search finds the flight time between every pair of points without leaving the geofence. The Held-Karp algorithm then picks the delivery order with the lowest total waiting time, and its answer is exact for up to 12 people. Both run again each time a person is confirmed. The legs are smoothed into curves so the drone does not stop at every corner.

### Our best simulated mission

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/mission-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/mission-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/mission-dark.svg">
  <img src="images/mission-light.svg" alt="Animated map of a simulated mission over a 10 hectare area, drawn from the flight log. Blue lines show the Scout's path and orange lines the Delivery drone's path. 19 of 25 people were geotagged with a median error of 0.47 metres, 14 relief kits were dropped, and the first kit was dropped 2 minutes 9 seconds after the start." width="100%">
</picture>

This replay comes from the flight log of a Webots run on 17 October 2026: a 10-hectare flooded village with 25 people and no manual input after Start. Of the 14 kits, 13 landed within 2 m of a person and 7 within 1 m. Both drones were back on the ground after 29 min 13 s.

The 0.47 m median uses the most accurate geotag for each person. Six people were not found, and three of the 19 geotags later drifted to more than 3.5 m off. The simulated Delivery drone carried 25 kits, while the rack we designed holds ten.

Our results so far come from simulation and bench tests. Flight tests come next.

### Safety

- **Separation:** the drones use different altitude layers, and the Delivery drone gives way by climbing.
- **Link loss:** a backup radio takes over. If that fails too, the drone holds position and then returns.
- **Automatic return:** low battery or leaving the geofence sends the drone home.
- **Loss of the Scout:** the Delivery drone takes over the search.
- **Manual control:** each drone has a separate radio transmitter, so a safety pilot can take over.

## Team

Team JATAU is led by Sutirtha Halder ([SingularisX](https://github.com/SingularisX)) with [ZG0D-FF](https://github.com/ZG0D-FF) as co-lead. To ask about the project, write to me on [LinkedIn](https://www.linkedin.com/in/sutirtha-halder).

Text and images © 2026 Team JATAU. All rights reserved.
