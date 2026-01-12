Commands are the primary way to generate **Benign Traffic** in IoT-Sim. They simulate standard network operations, allowing you to test connectivity between nodes and verify that the network is functioning correctly before launching attacks.

## How to Send a Command

Sending a command is a simple process done through the context menu of any node.

### 1. Open the Network Traffic Menu
1.  **Right-click** on the node you want to act as the **Source** (Sender). This can be a Router or any Device.
2.  Select **"Network Traffic"** from the pop-up menu.
3.  The **Properties Panel** will open on the right side of the screen, automatically switching to the traffic tab.

### 2. Configure the Command
In the right panel, you will find the configuration form. Set the following parameters:

| Parameter | Description |
| :--- | :--- |
| **Command** | The specific function to execute. The list will display default commands or custom commands from any external library you have imported. |
| **Target** | The destination node(s). Select an IP address from the dropdown list. Depending on the command type, you may be able to select **one or more** targets. |

### 3. Execute
Once configured, click the **"Execute"** button at the bottom of the panel.

## What Happens Next?
Immediately after clicking "Execute":

1.  **Visual Feedback:** You will see **black dashes** (packets) appearing on the connection line, moving from the Source node towards the Target node.
2.  **Console Logs:** If you open the Developer Tools (`F12`), you can see the detailed log of the packet creation and delivery.