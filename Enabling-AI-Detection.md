The **Cyber Shield** is the built-in Intrusion Detection System (IDS) of IoT-Sim. It uses deep learning models (TensorFlow.js) to analyze network packets in real-time as they traverse the connections between nodes.

## How to Enable Detection

In IoT-Sim, detection is deployed on a **per-connection** basis. This simulates installing a network tap or enabling an IDS feature on a specific router interface.

### 1. Select a Connection
Click directly on any **connection line** on the canvas.

### 2. Open Connection Settings
The **Connection Settings** modal will appear. Locate the section labeled **"Cyber Shield"**.

### 3. Toggle Activation
Switch the **"Enable Cyber Shield"** toggle to **ON**.
> Once enabled, the simulator will start passing every packet traveling through this link into the neural network for classification.

## Selecting an AI Model

The Cyber Shield is model-agnostic. You can choose which "brain" protects the connection. If you have trained your own model using Python or TensorFlow.js, you can load it into the simulator (via *File > Import Models*) and select it here. This allows you to compare the performance of different architectures.

## Real-Time Feedback

As soon as the shield is active, visual indicators will appear on the canvas to show the AI's verdict:

| Indicator | Status | Description |
| :--- | :--- | :--- |
| **🔵 Blue Dot** | **Analyzing** | The model is active but needs more samples to make a confident prediction. |
| **🟢 Green Dot** | **Benign** | The traffic is classified as normal/safe. |
| **🔴 Red Dot** | **Malicious** | The AI has detected an attack pattern. |

> **Advanced Tip:** To see the exact probability score, open the browser's Developer Console (`F12`).