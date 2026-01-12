Once you have a **Computer** node configured, you can use the **Phantom Attacker** module to simulate malicious network scenarios. This is essential for testing if your **Cyber Shield** can correctly detect anomalies in traffic patterns.

## Accessing the Attack Panel
1.  **Select a Computer Node:** Click on any node with the laptop icon on the canvas.
2.  **Open the Phantom Attacker Tab:** In the side panel, click on the tab labeled **"Phantom Attacker"**.

> **Note:** If this tab is disabled or missing, ensure the selected node is of type "Computer" and not "IoT Device".

## Configuring an Attack
The panel allows you to customize the attack using scripts from loaded libraries.

| Parameter | Description |
| :--- | :--- |
| **Attack** | Choose the specific attack type. |
| **Target** | Select the IP address of the victim node or targets |

## Execution & Control

### Starting the Attack
Click the **"Launch attack"** button at the bottom of the panel.

**What to expect:**
* **High Traffic Volume:** Unlike single commands, attacks usually generate a continuous stream of packets.
* **Visual Feedback:** You will see a dense stream of black dashes moving rapidly towards the target.
* **Network Congestion:** If the intensity exceeds the connection's bandwidth, packets may start queuing or dropping.

## Using Custom Attacks
IoT-Sim is extensible. If the standard attacks are not enough, you can write your own JavaScript attack vectors (see **[[API: Creating Attacks]]**) and import them.

1.  Write your script.
2.  Import it via **File > Import External Library**.
3.  In the **Phantom Attacker** panel, your custom attack will appear in the list.