Commands are the primary way to generate **Benign Traffic** in IoT-Sim. They simulate standard network operations, allowing you to test connectivity and generate baseline datasets before launching attacks.

## Accessing the Network Traffic Panel
1.  **Select a Node:** Click on any node (Router, Device, or Computer) on the canvas.
2.  **Open the Network Traffic Tab:** In the side panel, click on the tab labeled **"Network Traffic"**.

## Configuring a Command
The panel allows you to customize the command using functions from loaded libraries.

| Parameter | Description |
| :--- | :--- |
| **Command** | Choose the specific function to execute (e.g., `cmd_ping`, `cmd_read_sensor`). |
| **Target** | Select the IP address of the destination node or targets. |

## Execution & Control

### Sending the Command
Click the **"Execute"** button at the bottom of the panel.

**What to expect:**
* **Discrete Traffic:** Unlike attacks, commands usually generate a specific number of packets (request/response).
* **Visual Feedback:** You will see black dashes moving from the source to the target.
* **Response:** If the target has an active Interceptor, you may see return traffic.

## Using Custom Commands
IoT-Sim is extensible. If the standard commands are not enough, you can write your own JavaScript command functions (see **[[API: Creating Commands]]** and **[[API: Creating Interceptors]]**) and import them.

1.  Write your script.
2.  Import it via **File > Import External Library**.
3.  In the **Network Traffic** panel, your custom command will appear in the list.