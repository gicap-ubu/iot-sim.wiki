In IoT-Sim, an **Interceptor** acts as the "brain" or the operating logic of a network node. While Commands and Attacks *initiate* traffic, Interceptors determine how a device *reacts* when it receives a packet.

Without an interceptor, a node is effectively passive; it receives packets but does nothing with them. By attaching an interceptor script, you define the device's behavior (e.g., acting as a Web Server, a generic IoT sensor, or a Firewall).

## The Function Structure

To create a valid interceptor, you must define a function that accepts two arguments.

```javascript
/**
 * @param {Object} self - The receiver device
 * @param {Object} packet - Incoming packet
 * @returns {void}
 */
function intcp(self, packet) {
    // Logic to intercept packets...
}
```

Unlike Commands/Attacks, Interceptors are **event-driven**. This function is triggered automatically by the simulator kernel every time a packet arrives at the node's network interface.

### Naming Convention & Device Targeting
The name of your function is critical. It determines **which types of devices** are allowed to use this logic.

You must use one of the following names to register your function:

| Name | Target Device Type | Description |
| :--- | :--- | :--- |
| **`intcp`** | **All Devices** | This is the **default** interceptor. If used, this logic can be assigned to and executed by **any** type of node. |
| **`intcp_router`** | **Routers Only** | This logic is restricted. It will only execute on nodes defined as **Routers**. |
| **`intcp_iot`** | **IoT Devices Only** | This logic is restricted. It will only execute on nodes defined as **IoT Devices**. |
| **`intcp_computer`** | **Computers Only** | This logic is restricted. It will only execute on nodes defined as **Computers/Laptops**. |

## The Context Objects
When a packet arrives, the simulator passes two arguments to your function to allow you to inspect the data and formulate a response.

### Argument 1: The `self` Object (Source)
This object represents the device executing the command. It provides the following read-only properties:

| Property | Type | Description |
| :--- | :--- | :--- |
| **`self.mac`** | `String` | MAC address of the executor device. |
| **`self.ip`** | `String` | IP address of the executor device. |
| **`self.name`** | `String` | Name of the device (as shown on the canvas). |
| **`self.type`** | `String` | Type of device (e.g., "PC", "IoT Device", "Router"). |
| **`self.send`** | `Function` | Function to send a packet (`packet => void`). |

### Argument 2: The `packet` Object (Incoming)
This object represents the data currently arriving at the device. You inspect its properties to decide if and how to react.

| Field | Type | Description |
| :--- | :--- | :--- |
| **`srcIP`** | `String` | **(Required)** Source IP address (usually `self.ip`). |
| **`dstIP`** | `String` | **(Required)** Destination IP address. |
| **`transportProtocol`** | `Number` | **(Required)** Protocol ID (6=TCP, 17=UDP, 1=ICMP). |
| **`totalBytes`** | `Number` | **(Required)** Total size of the frame in bytes. |
| `srcPort` | `Number` | Source port (e.g., 12345). |
| `dstPort` | `Number` | Destination port (e.g., 80, 443). |
| `applicationProtocol`| `Number` | Application protocol ID (Optional). |
| `payload` | `String` | Payload content string. |
| `headerSize` | `Number` | Size of the headers. |
| `payloadSize` | `Number` | Size of the payload. |
| `ttl` | `Number` | Time To Live. |
| `type` | `Number` | ICMP message type (0=Reply, 8=Request). |
| `code` | `Number` | ICMP message code. |
| `identifier` | `Number` | ICMP identifier. |
| `sequence` | `Number` | ICMP sequence number. |
| `tcpFlags` | `Number` | TCP flags bitmask (FIN=1, SYN=2, RST=4, PSH=8, ACK=16, URG=32). |

## Example Implementation
Here is an example of how to manually detect and construct the packet object and send it using `self.send()`.

```javascript
/**
 * Respond to a ping.
 */
function intcp(self, packet) {
    if (packet.transportProtocol == 1 && packet.type == 8) {
        const payload = "Pong response";
        const headerSize = 8;
        const payloadSize = new TextEncoder().encode(payload).length;

        const packet = {
            srcIP: self.ip,
            dstIP: packet.srcIP,
            transportProtocol: 1,
            payload,
            totalBytes: headerSize + payloadSize,
            headerSize,
            payloadSize,
            timestamp: new Date(),
            ttl: 64,
            type: 0,
            code: 0,
            identifier: packet.identifier,
            sequence: packet.sequence,
        };

        self.send(packet);
    }
}
```