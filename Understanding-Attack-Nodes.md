In **IoT-Sim**, not all devices are created equal. To simulate a realistic cyber-threat scenario, the simulator enforces a strict distinction between standard devices and compromised nodes capable of launching attacks.

## The "Computer" Node
The **Computer** is a specialized node type designed to act as an aggressor or a powerful traffic generator.

* **Icon:** Represented by a laptop/computer icon.
* **Role:** While it can function as a normal network client, it is the **only** node type capable of executing the **Phantom Attacker** scripts.
* **Why this distinction?** In real IoT networks, simple sensors typically do not have the processing power to generate massive DDoS floods. By restricting attacks to "Computer" nodes, the simulation remains logically consistent.

## How to Create an Attack Node

1.  **Insert a Node:**
    Use the **Insert > Device** menu.
2.  **Select Type:**
    In the configuration modal, select **"Computer"** from the "Type" dropdown list.
3.  **Verify:**
    The node on the canvas will change its icon to a laptop.

> **Note:** If you try to launch an attack script from a standard "IoT Device", the simulator will disable the attack options, as these devices lack the "Phantom Attacker" capability.

## The Phantom Attacker Panel
When you select a **Computer** node, a special tab appears in the Side Panel called **"Phantom Attacker"**.

This tab is the control center for malicious activity, allowing you to:
* **Select Attack Type:** Choose between pre-defined attacks or custom scripts.
* **Configure Parameters:** Select the target(s) of the attack.
* **Inject:** Launch the attack into the network.