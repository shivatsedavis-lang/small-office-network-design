
# SMALL OFFICE NETWORK TOPOLOGY

## 1. Network Design
Topology: Star Topology

## 2. Network Structure

The router connects to the central switch.
The switch connects to five computers,
one network printer and one wireless
access point.

## 3. Network Diagram

```mermaid
flowchart TD
    Internet --> Router
    Router --> Switch
    Switch --> PC1[Computer 1]
    Switch --> PC2[Computer 2]
    Switch --> PC3[Computer 3]
    Switch --> PC4[Computer 4]
    Switch --> PC5[Computer 5]
    Switch --> Printer
    Switch --> AP[Wireless Access Point]
    AP --> Phone[Wireless Devices]
```

## 4. Network Explanation

- Router: Connects the LAN to the internet.
- Switch: Connects wired devices.
- Computers: Share network resources.
- Printer: Provides shared printing.
- Access Point: Provides wireless connectivity.

## 5. Conclusion

This star topology provides an organized
network for a small office.

