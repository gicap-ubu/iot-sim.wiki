The `analyze.js` file acts as the critical bridge between the simulator's raw packet stream and your TensorFlow model.

For the simulator to communicate with your AI, this file **must contain a specific function named `analyze`**. The simulator will automatically call this function every time a packet passes across a connection where the **Cyber Shield** is active.

## Global Context

The simulator automatically injects two global variables into the execution context of this script:
* **`tf`**: The full TensorFlow.js library.
* **`model`**: The loaded neural network instance.

## The Function Signature
The simulator looks for a global function with the exact name `analyze`. It passes the packet data as the sole argument.

```javascript
/**
 * @global tf - The TensorFlow.js library
 * @global model - The loaded AI model
 * @param {Object} packet - The raw packet metadata from the simulator.
 * @returns {boolean} - Return true if the packet is MALICIOUS, false if BENIGN, or void if is waiting.
 */
function analyze(packet) {
    // Your logic here...
}
```
### Packet Data
The `packet` object contains all the simulated headers and metadata. Your function must decide which of these fields are relevant for your specific model.

| Field | Type | Description |
| :--- | :--- | :--- |
| **`srcIP`** | `String` | Source IP address of the packet. |
| **`srcPort`** | `Number` | *(Optional)* Source port of the packet. |
| **`dstIP`** | `String` | Destination IP address of the packet. |
| **`dstPort`** | `Number` | *(Optional)* Destination port of the packet. |
| **`transportProtocol`** | `Number` | Transport protocol ID (e.g., 6 for TCP, 17 for UDP). |
| **`applicationProtocol`** | `Number` | *(Optional)* Application protocol ID. |
| **`payload`** | `String` | *(Optional)* Payload content of the packet. |
| **`totalBytes`** | `Number` | Total bytes of the packet. |
| **`headerSize`** | `Number` | Header size of the packet. |
| **`ttl`** | `Number` | Time to live (TTL) of the packet. |
| **`type`** | `Number` | ICMP message type (e.g., `0`=ECHO_REPLY, `8`=ECHO_REQUEST). |
| **`code`** | `Number` | ICMP message code (`0` = no code). |
| **`identifier`** | `Number` | ICMP message identifier. |
| **`sequence`** | `Number` | ICMP message sequence number. |
| **`tcpFlags`** | `Number` | TCP flags bitmask. Values: `FIN=1`, `SYN=2`, `RST=4`, `PSH=8`, `ACK=16`, `URG=32`. |