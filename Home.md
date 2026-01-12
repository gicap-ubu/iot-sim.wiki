**IoT-Sim** is a web-based simulation tool developed at the **University of Burgos (UBU)**. It is designed to model Internet of Things (IoT) environments, simulate network traffic, and test **Attack Detection** models using Artificial Intelligence.

## Launch the Simulator
You do not need to install any software to use the core features. Access the simulator directly in your browser:

**[Open IoT-Sim Web](https://gicap-ubu.github.io/iot-sim/)**

## Key Features
* **Visual Network Design**: Interactively create and configure IoT network topologies. Add, edit, connect, and remove nodes like Routers, IoT Devices, and PC Attackers.
* **Traffic Simulation**: Simulate benign network traffic flows between connected devices.
* **Attack Generation**: Inject controlled cyberattacks, such as Denial of Service (DoS), to test network resilience and detection models.
* **AI-Based Intrusion Detection**: Load your own pre-trained TensorFlow.js models to analyze network traffic in real-time and visualize intrusion detections.
* **Configurable Network Conditions**: Introduce network variability, such as latency and bandwidth limitations, to evaluate model performance under realistic conditions.
* **Client-Side Architecture**: Runs entirely in the user's browser, making it highly accessible and eliminating the need for expensive hardware or complex server deployments.
* **Extensible**: Users can import external scripts to add new custom commands or attack types, extending the simulator's capabilities.

## Available Resources
Access the ready-to-use resources directly from the repository:

* **[Network Topologies Collection](https://gicap-ubu.github.io/iot-sim/resources/topologies/)**
  Pre-designed network scenarios (`.yaml` files) ready to import.

* **[Command & Attack Libraries](https://gicap-ubu.github.io/iot-sim/resources/libs/)**
  JavaScript libraries containing custom attacks and commands.

* **[Pre-trained AI Models](https://gicap-ubu.github.io/iot-sim/resources/models/)**
  Compiled TensorFlow.js models (`.zip` files) ready for intrusion detection.