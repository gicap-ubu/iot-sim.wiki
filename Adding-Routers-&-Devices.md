The fundamental building blocks of any network in **IoT-Sim** are nodes. The simulator supports two main categories: **Routers** (traffic directors) and **Devices** (end-points).

## How to Add a Node
There are three ways to add elements to the workspace:

### A. Context Menu (Recommended)
1.  **Right-click** anywhere on the empty canvas.
2.  Select **"Insert Router"** or **"Insert Device"** from the popup menu.
3.  The node will appear exactly where you clicked.

### B. Menu Bar
1.  Go to the top menu and click **Insert**.
2.  Select the desired node type.
3.  The node will be spawned in the center of the current view.

### C. Keyboard Shortcuts
* Press **`⌘ + ⇧ + R`** to insert a **Router**.
* Press **`⌘ + ⇧ + D`** to insert a **Device**.

## Configuring Nodes
When you insert a **Node**, a configuration modal may appear, or you can edit it later in the Side Panel. The most critical setting is the **Device Type**, as it determines the node's capabilities.

| Device Type | Functionality |
| :--- | :--- |
| **IoT Device** | Represents standard hardware (sensors, cameras, mobiles). It generates **Benign Traffic**. |
| **Computer** | Represents a more powerful node. **Only "Computer" nodes can be configured to launch Attacks**. |

> **Important:** If you plan to simulate a cyber-attack, you must add at least one node of type **Computer** to act as the attacker.

## Managing Nodes

### Moving Nodes
Simply **click and drag** any node to organize your topology. The connections will automatically update and follow the node.

### Editing Properties
Click on any node to open the **Properties Panel** on the right side of the screen. In the **"Configuration"** tab, you can:
* **Name:** Rename the device.
* **Type:** Change between *IoT Device* and *Computer*.
* **IP Address:** View the auto-assigned IP.

### Deleting Nodes
To remove a node from the canvas:
1.  **Right-click** on the node and select **"Delete"**.
2.  Alternatively, select the node and click the **Delete** button in the Properties Panel.

> **Note:** Deleting a node will automatically remove all connections attached to it. If you made a mistake, use the **Undo** button in the top menu.