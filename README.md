# Helios Mk-II: an autonomous GPS rover with AI mission narration

A six-wheel rocker-bogie style rover that drives to a GPS target, scans obstacles with LiDAR and a camera, replans around them, and narrates its mission in plain language.

**What's in this repo:** the 3D-printed chassis and suspension (`3D Files/`), a custom PCB (`PCB_Files/`), schematics (`Schematics/`) and the bill of materials (`BOM.csv`). The navigation and narration software isn't in this repo yet.

## Project Description

Helios Mk-II is an autonomous rover engineered to actively analyze and understand its environment rather than just driving between coordinates. The core navigation loop is straightforward: the rover is given a target GPS location and determines its own path to the destination. When encountering an obstacle, it avoids forcing a path; instead, it decelerates, scans the surroundings using its integrated LiDAR and camera payload, maps out a local environment model, and dynamically computes a safe detour or calculates an entirely new route if the path is completely blocked.

To bridge the gap between complex robotics and user experience, Helios features an AI-powered mission narration engine. Rather than outputting standard, dry terminal logs, the system synthesizes the navigation telemetry into a real-time narrative. Every sudden obstacle, recalculated path, or mission milestone is translated into a live commentary stream, transforming standard autonomous data tracking into an engaging, story-driven experience.

Beyond navigation, the rover includes a dedicated research mode designed for localized data collection. While traversing an area, the platform captures high-resolution imagery and logs environmental telemetry, geotagging all data points with precise GPS coordinates. This payload data can be extracted post-mission for specialized applications like agricultural monitoring, plant disease detection, or environmental mapping, making the vehicle a highly capable mobile sensor platform.

Future development plans include a hardware-linked follow-me mode. In this configuration, the rover tracks a dynamic target—such as a mobile device interface—instead of a fixed geographic coordinate. While following, the AI narration engine remains fully active, contextualizing the local environment and interactions in real time to turn a routine field test into an interactive demonstration.

At its core, Helios Mk-II integrates robotics, computer vision, autonomous navigation, embedded systems, and generative AI into a single cohesive platform. The objective extends beyond basic mobility; the project aims to deliver an intelligent system capable of environmental awareness, autonomous decision-making, high-utility data collection, and intuitive human-robot interaction.



## Build Guide
### Step 1: The Main Chassis & Pillars

Start by printing out the main base. Next, grab the B and C pillars. You’ll need to pop M3 nuts right into the slots on the pillars themselves, then secure them by driving M3 screws up from the bottom of the base. Go ahead and repeat this process for both sides. Once the pillars are locked down, take the B and C pillar stabilizers and slide them in from the top—they should just drop right into place. After that, use a bit of glue to secure the canopy onto the Main Base.

<img width="1613" height="985" alt="Screenshot 2026-07-14 175820" src="https://github.com/user-attachments/assets/424056d0-a0db-4e80-91a6-58528199f2a5" />

<img width="1557" height="958" alt="Screenshot 2026-07-14 175916" src="https://github.com/user-attachments/assets/8f4ca94f-7098-4720-a718-173cc359a118" />

<img width="901" height="836" alt="Screenshot 2026-07-14 175949" src="https://github.com/user-attachments/assets/a514b542-b4de-45fb-8319-a7d380a57076" />

### Step 2: The Differential, Pillars, and Roofs

Next up is the differential plate. Insert M3 nuts into the diff connector, and secure it by screwing it in from the bottom of the C pillar stabilizer plate. Use the same method as the pillar mounting to attach the rear wing. Once those are in place, you can just magnetically snap roof A and roof B onto the top.

<img width="1597" height="936" alt="Screenshot 2026-07-14 180039" src="https://github.com/user-attachments/assets/7395b1c2-b1d8-43aa-85db-7a169b6dd8aa" />

<img width="360" height="336" alt="Screenshot 2026-07-14 180005" src="https://github.com/user-attachments/assets/35ef58c7-fbf8-4cd8-a419-065504f3959b" />

### Step 3: The Suspension & Carbon Fiber Rods

Moving on to the B pillars, press-fit two ball bearings into each side. Once those are seated, take the main connector and fasten it onto the small pendulum piece using four screws. Now grab your carbon fiber rods, cut them down to 15 cm and 17 cm lengths, and secure them directly into the main connector.

<img width="1182" height="603" alt="Screenshot 2026-07-14 180230" src="https://github.com/user-attachments/assets/a1b25e17-7311-49e5-8aee-b889cd64180f" />

<img width="1472" height="865" alt="Screenshot 2026-07-14 180146" src="https://github.com/user-attachments/assets/ca6a90e6-1967-433d-b47f-09b1beef1a62" />

### Step 4: The Bogie and Front Steering Setup

Mount the bogie connector to the rear, and fit the servo holder onto the front. Make sure to press two ball bearings into the bogie connector, then bolt the entire bogie assembly together using an M6 bolt.

<img width="1286" height="682" alt="Screenshot 2026-07-14 180300" src="https://github.com/user-attachments/assets/f9840290-c493-460b-808f-3f86586f794e" />

<img width="426" height="325" alt="Screenshot 2026-07-14 180332" src="https://github.com/user-attachments/assets/69427691-d943-445b-818d-a0fe0fa63c0b" />

To link up the front connector to the front motor housing, you'll first need to mount the servo motor into the front servo housing connector. Once the servo is seated, the front assembly hooks right on with a few screws. For the middle and rear sections, simply slide the motor housings into place and lock them down with screws, then press the motors inside.

<img width="1412" height="792" alt="Screenshot 2026-07-14 180614" src="https://github.com/user-attachments/assets/c0519f7f-481c-42f7-aa37-8529a57568d5" />

### Step 5: Linking the Pendulums & Differential

For the top section, take the pendulum connector and secure it onto the pendulum using an M5 bolt to bridge both sides.

To get the differential linkage hooked up, take the diff and a ball bearing. Pop the bearing inside the diff connector, then bolt the connector onto the differential using an M5 bolt. Make sure to tighten this diff connector piece just a little bit so it has room to pivot. Next, take the LR66 linkages and screw them onto both ends of the diff. Finally, grab an M6 bolt and attach the pendulum connector directly to the LR66.

<img width="1757" height="963" alt="Screenshot 2026-07-14 180712" src="https://github.com/user-attachments/assets/652a6ecf-1767-4a85-b66f-38089d866d53" />

### Step 6: Final Assembly & Electronics

With everything linked up, you can go ahead and pop the wheels onto the motor shafts. To get the electronics and your custom PCB mounted inside the chassis, just follow the electronics placement guide and refer to the main wiring diagram to get all your connections sorted.

<img width="1382" height="756" alt="Screenshot 2026-07-14 180737" src="https://github.com/user-attachments/assets/9d19b429-ddfe-48fe-808d-9ed601ca19bc" />

<img width="618" height="870" alt="image" src="https://github.com/user-attachments/assets/7f60601c-77b1-45d8-809b-c6a5a4e78ec4" />


