# Getting Started

## Power On
Screw in the supplied USB>M12 cable to the Nucleus and plug the USB end into a power source.

## Startup Behavior
Once power is applied, the unit will boot and automatically start its networking software. The Wi-Fi network will automatically establish with any other nodes with matching configuration in range. A Wi-Fi access point will start up to allow wireless access to the node. The onboard LoRa card will power up and if running the default Meshtastic firmware will begin broadcasting BLE availability. The monitor web page will also auto start.

## Accessing the Unit

### Wi-Fi Access Point
Connect to the Wi-Fi AP just like any other AP. 
- **Default password:** `52235223`
- **Important:** Be sure the device you are connecting does not have a static IP, or if it does have a static IP, that it is on the correct subnet.

### LoRa Radio (Meshtastic)
If running the default Meshtastic firmware, connect via BLE.
- **Default password:** `123456`

### SSH Access
- **Default username:** `natak`
- **Default password:** `52235223`

### Ethernet Connection
The unit/Wi-Fi mesh can also be accessed via the ethernet connection.

## Web Interface
Once the node has booted and your device is connected, the unit's onboard web page can be accessed at `<node IP>:5000` for monitoring mesh statistics and device controls.
