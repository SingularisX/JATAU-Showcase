# JATAU RescueSwarm

Two drones that work as a pair after a flood. One searches 10 hectares and works out where people are stranded. The other brings each of them a relief kit.

*The source code is private while we compete in NIDAR. This page shows what we are building and how far it has got.*

<picture>
  <source media="(max-width: 600px)" srcset="images/drone-phone.webp">
  <source media="(prefers-color-scheme: dark)" srcset="images/drone-dark.webp">
  <img src="images/drone-light.webp" alt="3D render of the six-rotor delivery drone taken apart. From top to bottom: flight control and GPS, battery and radio link, the vision computer, the frame with its six arms, and ten relief kits between the landing legs." width="100%">
</picture>

<sub>3D render of our delivery drone design, not a photo.</sub>

## Where the project stands

| Part | How far it has got |
|---|---|
| Finding people from the air | **Bench-tested.** Runs on a real Raspberry Pi 4B. The final flight computer is not chosen yet |
| Two-drone mission | **Simulated.** The best run located 15 of 25 people and dropped 14 kits |
| Ground station | **Bench-tested.** Earlier versions showed live data from a real autopilot and Pi camera |
| Kit rack | **Designed.** The CAD model passes 47 geometry tests. The first print is next |
| Both aircraft together | **Not flown yet.** One drone flies first |

Last updated December 2026.

## How a mission runs

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/system-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/system-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/system-dark.svg">
  <img src="images/system-light.svg" alt="Diagram. Two drones, each with a camera, a Raspberry Pi and a flight controller, share a field Wi-Fi with the ground. The delivery drone also has a kit rack, which is not connected yet. On the ground are the mission console, a ground station and a safety pilot with a separate transmitter." width="100%">
</picture>

1. The operator loads the search area and presses **Start**.
2. The scout takes off and searches the most likely places first.
3. When its camera finds a person, the scout checks from above and sends the position to the other drone.
4. The delivery drone flies to people in the order that keeps their total waiting time shortest. It looks for each person again before it drops a kit.
5. Both return when the area is covered, the battery is low or time runs out. If the scout goes silent, the delivery drone takes over its search.

A safety pilot with a separate radio transmitter can take over at any time.

## Our best simulated mission

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/mission-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/mission-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/mission-dark.svg">
  <img src="images/mission-light.svg" alt="Timeline of one 30 minute simulated mission. Fourteen lines, one per relief kit, each running from the first sighting of a person to the moment the kit was dropped. Eleven kits landed within 1 metre of the person and three landed further away." width="100%">
</picture>

Each line runs from the first time a drone saw a person to the kit being dropped. This is run 21 in the Webots simulator, recorded on 11 October 2026.

Ten of the 25 people were never located. Three kits landed more than 1 m from the person, and one person waited more than six minutes after being seen.

## How the search decides where to look

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/search-still.webp">
  <img src="images/search.webp" alt="3D animation of a simulated search. Each column is a patch of ground and its height is the chance that someone is still there. Columns sink as the drones search them and rise around each person found. The run ends with six people found and six kits delivered in 11.2 minutes." width="100%">
</picture>

Each column is a patch of ground, and its height is the chance that someone is still there. A patch sinks once a camera has seen it. When a drone finds a person, the unsearched patches nearby rise, because flood survivors tend to gather on the same roofs and high ground.

This is a smaller test than the mission above, with six people to find.

## Still to do

- [ ] Print one slot of the kit rack and connect it to the mission software
- [ ] Test the field network with two drones on the ground
- [ ] Fly one drone, then both

## Team

Team JATAU is led by Sutirtha Halder ([SingularisX](https://github.com/SingularisX)) with [ZG0D-FF](https://github.com/ZG0D-FF) as co-lead. To ask about the project, write to me on [LinkedIn](https://www.linkedin.com/in/sutirtha-halder).

Text and images © 2026 Team JATAU. All rights reserved.
