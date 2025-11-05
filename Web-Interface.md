![Full Mesh](images/full_mesh.png)

# Web Interface

The Nucleus V1 includes an onboard web interface accessible at `<node IP>:5000` that provides monitoring and control capabilities.

## Overview
The Wi-Fi tab shows the node's hostname and local Wi-Fi MAC address in the upper right corner. Each mesh connection is displayed as a card below. Navigation buttons are in the upper right corner.

## Navigation
[Information about web interface layout and navigation to be added]

## Mesh Statistics
BATMAN-adv creates a layer 2 connection so statistics are based on MAC addresses vs IP. Each connection card shows:

- **Connected Device MAC Address**: The MAC address of the connected device
- **Last Seen**: Time since the last OGM message from that node
- **Throughput**: Batman's estimate of the connection throughput (could vary from actual throughput)
- **Next Hop**: The next hop to get to that node
  - If there is a direct connection, the next hop will be the end node's MAC
  - If the connection is moving through another node, that node's MAC address will show in the next hop section

## Device Controls
[Information about available device controls to be added]

## Monitoring Features
[Details about monitoring capabilities to be added]
