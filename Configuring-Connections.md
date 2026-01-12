In **IoT-Sim**, connections are not just visual lines, they simulate the physical constraints of the network (latency, speed) and act as the deployment point for the **Cyber Shield** (Attack Detection System).

## Establishing a Connection
Connections are created from the **Device** to the **Router**.

1.  Ensure you have at least one **Router** and one **Device** (IoT or Computer) on the canvas.
2.  Select the **Device** you want to connect.
3.  Open the **"Network Traffic"** tab in the **Properties Panel** (right side).
4.  Click the **"Connect"** button.
    * *The simulator will automatically draw a line to the nearest available Router.*

> **Note:** Currently, the simulator supports star topologies where devices connect to a central router or gateway.

## Editing Connection Properties
To modify the parameters of a specific link, simply **click on the connection line** on the canvas. This will open the **Connection Settings** modal.

### Network Parameters
You can adjust the following values to simulate different network environments:

| Parameter | Unit | Description |
| :--- | :--- | :--- |
| **Latency** | `ms` | The base delay for packet transmission. Higher values simulate distance or congestion. |
| **Variability** | `ms` | Random variation added to the latency to make the simulation more realistic. |
| **Bandwidth** | `bytes/s` | The maximum data transfer rate. Limits how many packets can travel simultaneously. |

## The Cyber Shield (AI Detection)
This is the core feature of **IoT-Sim**. Inside the Connection Settings, you will find the **Cyber Shield** toggle.

* **Enable Cyber Shield:** When checked, the simulator activates the selected TensorFlow model to analyze every packet passing through this specific link.
* **Select Model:** Choose which AI model to use for detection. To import custom models, you must upload them via the "File > Import Models" menu.

## Real-Time Visual Indicators
IoT-Sim provides distinct visual feedback for both the AI analysis status and the actual data flow.

### The Cyber Shield Indicator (The Dot)
When **Cyber Shield** is enabled for a connection, a small colored dot appears at the connection interface. This dot indicates the AI's current verdict based on the traffic it is analyzing:

* **🔵 Blue (Analyzing):** The model is active but gathering data. It has not yet made a confident prediction.
* **🟢 Green (Safe):** The AI classifies the traffic as **Benign**. Everything is normal.
* **🔴 Red (Danger):** The AI has detected an **Attack** (e.g., DDoS) with high probability.

### Traffic Flow Animation
Separate from the AI status, you can see the actual packets traveling through the network:
* **Black Dashes:** Represent data packets moving along the connection line.
* **Direction:** The animation flows from the source to the destination.

> **Tip:** If you see the **dot turn Red** but the **black dashes** continue moving, it means the attack is active and being detected in real-time. Check the Developer Console (`F12`) for the specific detection score.