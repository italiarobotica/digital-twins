# Italia Robotica — Digital Twins

This repository hosts the **official Digital Twins** for all
Italia Robotica platforms.

Each Digital Twin follows the **OpenRGD cognitive embodiment standard**
and is structured to support:

- Full multi-domain self-model (00_core → 06_ether)
- Interoperability with Isaac, ROS2, Unity and other ecosystems
- Real–to–sim synchronization via the RGD-OS runtime
- Consistent Twin-A / Twin-B pairing (verifiable identity)

## Layout

Each robot has its own directory:

- `bhl-humanoid/`
- `bhl-arm/`
- `mobile-base/`
- `proto-limb/`
- ...

Inside each robot directory:

- `spec/00_core .. 06_ether`
- `manifest.json`
- `README.md`

## Usage

Generate or update a Digital Twin:

``\bash
rgd alive robot.urdf --seed humanoid-basic
``\bash

Export towards your ecosystem of choice:

``\bash
rgd synapse ros2   --out synapse/ros2
rgd synapse isaac --out synapse/isaac
``\bash

> “Robots do not begin as machines.  
> They begin as models of themselves.”
