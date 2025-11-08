# Nucleus V1

## Overview

The Nucleus V1 at its core is an SBC, a Wi-Fi card and a LoRa card jammed into a 3D printed box with the required wiring to get power and an ethernet connection into the box and mounts for antennas to get the Wi-Fi and LoRa signals out.

## Core Components

### Wi-Fi Mesh Network
The Wi-Fi forms a layer 2 mesh network with other nodes configured to be in its network.

### LoRa Radio (Meshtastic)
The LoRa card acts as a normal standalone Meshtastic node. If you've used Meshtastic before you know exactly what to expect, it's managed by the official Meshtastic application.

## Design Philosophy

The philosophy here was a functional, cheap, modular system. The hardware is all discrete boards. If a better Wi-Fi card becomes available, throw it in and print a new case. If a user wants something different with their software, it's all Linux based and available on Github. The goal was never to compete with the higher end MANET systems, but to get hardware out that provides that base level functionality of a self healing mesh network for the lowest reasonable cost and with low complexity.

## Primary Use Case: ATAK Integration

At a basic level, that's it. The use case for a lot of guys is using the Nucleus to tie together an ATAK system. ATAK can use the Wi-Fi mesh connection immediately on connection, EUD's will auto discover other units on the mesh. And the Wi-Fi's high throughput compared to Meshtastic allows (basically) instantaneous position tracking, messaging, voice, pictures, etc. Then with the Meshtastic node onboard, and the official Meshtastic ATAK plugin it adds LoRa connectivity in parallel with the Wi-Fi connection so there is both the speed of the Wi-Fi network and the long range Meshtastic network running in parallel.

## Additional Features

### TAKserver and MediaMTX
In addition each node comes pre-loaded with TAKserver and MediaMTX turning as many nodes as you'd like into portable takservers.

### Network Integration
The Nucleus' ethernet connection is perfect for tying back to a Starlink connection which can then bridge the internet to the mesh over Wi-Fi.

### Reticulum and Nomadnet
Reticulum and Nomadnet are also onboard meaning users can use applications like Sideband or Meshchat, to communicate via Reticulum or log into the Nucleus itself and use it's onboard Nomadnet instance.

### Network Analysis Tools
Aircrack-ng provides a ton of functionality, currently only airmon is used to check Wi-Fi channel congestion to allow the Wi-Fi mesh channel to be switched to the clearest channel if desired.
