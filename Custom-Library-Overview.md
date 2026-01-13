The true power of IoT-Sim lies in its extensibility. While the default behaviors provides basic functionality, real-world research requires specific protocols and custom behaviors.

A **Custom Library** is a standalone JavaScript file (`.js`) that you create, which acts as a container for your own network logic.

## What is a Custom Library?
Think of a library as a "plugin" file. A single library file can contain multiple definitions for different behaviors. For example, you might create a file named `smart_home_protocols.js` that contains:
* **Commands** to turn on lights.
* **Interceptors** to simulate a specific brand of Smart Lock.
* **Attacks** to simulate a vulnerability specific to that protocol.

Once imported, these functions become available in the simulator's dropdown menus alongside the default options.

## The Three Components
You can define three types of behaviors within a library. Each serves a distinct role in the simulation lifecycle:

| Component | Role | Direction | Typical Use Case |
| :--- | :--- | :--- | :--- |
| **Command** | **Generator** | Outgoing (Source) | Simulating benign/normal traffic. |
| **Attack** | **Generator** | Outgoing (Source) | Simulating malicious traffic. |
| **Interceptor** | **Receiver** | Incoming (Target) | The "Brain" of a node. It decides how a device responds when it receives a packet. |

## Workflow
Developing a custom library follows a simple cycle:

1.  **Code:** Write your JavaScript file in your favorite external editor.
2.  **Import:** In IoT-Sim, go to **File > Import External Library** and select your `.js` file.
3.  **Assign:** To use Commands/Attacks, select your library in the "Network Traffic" or "Phantom Attacker" panels.
4.  **Test:** Run the simulation and observe the console logs for debugging.

## Why use Custom Libraries?
* **Protocol Simulation:** IoT-Sim is protocol-agnostic. You can simulate MQTT, CoAP, Zigbee, or proprietary industrial protocols simply by defining the payload structure in your scripts.
* **Dataset Generation:** By creating custom "Benign" commands and "Malicious" attacks, you can generate labeled datasets tailored exactly to your environment.
* **Vulnerability Testing:** You can script an Interceptor to intentionally be "vulnerable" to test if your Intrusion Detection System catches the exploit.