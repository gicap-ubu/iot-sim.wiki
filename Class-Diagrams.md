The core of the IoT-Sim simulator is built upon a rigorous object-oriented architecture, implemented in TypeScript. The following class diagram (based on the design specification) details the static structure of the system, defining how devices, connections, traffic, and security logic are modeled.

## Core Structure (The Foundation)

### `Network` (Singleton)
This is the main class that orchestrates the simulation. It acts as the container for all topology elements and manages persistence.

## Topology Entities (Devices and Connections)

### `Node` (Abstract Class)
This is the base entity for any addressable element in the network. It defines essential physical and network properties.

### Node Subclasses
* **`Device`**: Represents terminal nodes (Computers, IoT). It is the only class that integrates the security engine.
* **`Router`**: Specialized interconnection device.

### `Connection`
Models the physical link between two nodes, managing the medium's characteristics.

## Simulation Logic & Security
### `FlowGenerator`
The engine responsible for injecting synthetic traffic into the network based on user scripts.

### `PhantomAttacker`
Specialized controller for the execution of automated attacks.

### `CyberShield` (AI Engine)
The intelligent defense component coupled to `Device` type nodes.

## Traffic Hierarchy (Packets)
Traffic is modeled via a class hierarchy to represent different protocols.

### `Packet` (Base Class)
Contains universal metadata for any PDU.
* `srcIP`, `dstIP`, `srcMAC`, `dstMAC`.
* `transportProtocol` (Enum: TCP, UDP, ICMP).
* `applicationProtocol` (Enum: HTTP, FTP, SSH, etc.).
* `payload`, `totalBytes`, `timestamp`, `ttl`.

### Specific Protocols
* **`ICMPPacket`**: Adds specific control fields (`type`, `code`, `identifier`, `sequence`).
* **`TCPPacket`**: Implements connection-oriented flow control (`tcpFlags`, `sequence`, `acknowledgment`, `windowSize`).
* **`UDPPacket`**: Minimal structure over the base for unreliable transport (`length`, `checksum`).

## Full Class Diagram (UML)
The following diagram represents the complete structure defined in the system architecture.

<img width="100%" alt="uml_clases" src="https://github.com/user-attachments/assets/0ac1ba75-8916-4e4c-aadc-a42ca0e2ecbc" />