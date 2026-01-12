IoT-Sim allows you to persist your work by exporting the complete network topology and configuration settings to a local file. This is useful for sharing scenarios, backing up work, or switching between different test environments.

## The Project File (`.yaml`)
The simulator uses the **YAML** format to store project data. This file includes:
* **Nodes:** Positions, types (Router/Device/Computer), and names.
* **Connections:** Latency, bandwidth, and AI model configurations.

## Saving a Project
To save your current work:

1.  Go to the **Menu Bar** at the top.
2.  Click on **File > Save**.
3.  The browser will automatically download a file to your default downloads folder.

> **Tip:** We recommend renaming this file immediately to keep your experiments organized.

## Loading a Project
To restore a previously saved topology:

1.  Go to **File > Open...**.
2.  A system file dialog will appear.
3.  Select your `.yaml` file.
4.  The simulator will parse the file and reconstruct the network on the canvas.

> **Warning:** Loading a file will **overwrite** everything currently on the canvas. Ensure you have saved your current work before opening a new file.

## Creating a New Project
If you want to start from scratch without reloading the page:

1.  Go to **File > New File**.
2.  The canvas will be cleared, and all nodes will be removed.

## Sample Topologies
The repository includes a collection of pre-designed network layouts to help you get started quickly.

**[Browse Sample Layouts](https://gicap-ubu.github.io/iot-sim/resources/topologies/)**

To use them, simply download the `.yaml` and use the **File > Open...** feature in the simulator.