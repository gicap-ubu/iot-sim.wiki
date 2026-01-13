In IoT-Sim, an **Attack** is a JavaScript function designed to generate malicious traffic.

Unlike commands (which are discrete events that run once), an Attack is typically intended to run **continuously** or produce high-volume traffic.

## The Function Structure
To create a valid attack, you must define a function that accepts two specific arguments.

```javascript
/**
 * @param {Object} self - The executor device
 * @param {string | ...string} target(s) - IP address(es) of the target(s) device(s)
 * @returns {void}
 */
function atk_my_custom_attack(self, target | ...targets) {
    // Logic to build packets...
}
```
> Naming Convention: It is compulsory to prefix your command function names with `atk_`. The simulator relies on this prefix to register the function as a command. The system automatically formats the name for the dropdown menu by removing the `atk_` prefix and replacing underscores (`_`) with spaces.

## The Context Objects
When the attack is started, the simulator passes two arguments to your function to provide context about who is attacking and who is being attacked.

### Argument 1: The `self` Object (Attacker)
This object represents the device executing the command. It provides the following read-only properties:

| Property | Type | Description |
| :--- | :--- | :--- |
| **`self.mac`** | `String` | MAC address of the executor device. |
| **`self.ip`** | `String` | IP address of the executor device. |
| **`self.name`** | `String` | Name of the device (as shown on the canvas). |
| **`self.type`** | `String` | Type of device (e.g., "PC", "IoT Device", "Router"). |
| **`self.send`** | `Function` | Function to send a packet (`packet => void`). |

### Argument 2: Target(s)
This argument represents the destination(s) for the command.
* **Type:** `string` | `...string`
* **Description:** This contains the **IP address(es)** of the destination nodes. It will be a single string or a list of strings, depending on whether the user selects one or multiple targets in the interface.

## The Packet Object
To create a packet, you must simply define a JavaScript **Object** with the required properties.

You can include any of the following fields in your object:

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
Here is an example of how to manually construct the packet object and send it using `self.send()`.

```javascript
/**
 * Sends a dos attack.
 * 
 * DISPLAY NAME: "dos"
 * TARGET TYPE: array of strings
 */
function atk_dos(self, ...targets) {
    const portProtocol = 53;
    const ttlRange = [32, 128];
    const packetNum = 200;
    const headerSize = 8;

    for (let i = 0; i < packetNum; i++) {
        for (let j = 0; j < targets.length; j++) {
            const payload = randomString(128); // Private function
            const payloadSize = new TextEncoder().encode(payload).length;

            const packet = {
                srcIP: self.ip,
                dstIP: targets[j],
                srcPort: randomInt(1024, 65535),
                dstPort: portProtocol,
                transportProtocol: 17,
                applicationProtocol: portProtocol,
                payload,
                totalBytes: headerSize + payloadSize,
                headerSize,
                payloadSize,
                timestamp: new Date(),
                ttl: randomInt(ttlRange[0], ttlRange[1]),
            };

            self.send(packet);
        }
    }
}
```