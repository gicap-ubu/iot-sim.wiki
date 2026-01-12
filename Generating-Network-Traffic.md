In **IoT-Sim**, network traffic is not generated automatically; it is triggered by specific actions defined by the user. This gives you full control over when and how data flows through the network.

## Types of Traffic
The simulator distinguishes between two main categories of traffic, which is crucial for testing the AI detection models:

### 1. Benign Traffic (Normal)
* **Source:** Any node (IoT Devices or Computers).
* **Purpose:** Represents standard network operations, such as a sensor sending temperature data, a heartbeat signal, or a standard HTTP request.
* **Use Case:** Use this to establish a "baseline" of normal behavior or to train the AI on what safe traffic looks like.

### 2. Malicious Traffic (Attacks)
* **Source:** Only nodes of type **Computer**.
* **Purpose:** Represents cyber-attacks designed to disrupt the network or steal data.
* **Use Case:** Use this to test if the **Cyber Shield** correctly identifies and flags the anomaly.

## Prerequisites
Before generating any traffic, ensure that:

1.  **Nodes are placed:** You have at least one Sender (Device/Computer) and one Receiver (Router).
2.  **Connections are active:** A link exists between the nodes.
3.  **Cyber Shield (Optional):** If you want to analyze the traffic, ensure the Cyber Shield is enabled on the specific connection *before* sending packets.

## Traffic Generation Methods

There are two ways to initiate traffic in IoT-Sim:

* **Manual Commands:** Single, discrete events. Useful for debugging or simple connectivity tests.
* **Automated Scripts/Attacks:** Continuous or complex sequences of packets defined in JavaScript libraries.

Once triggered, traffic is visualized immediately on the canvas as **black dashes** moving along the connection lines.