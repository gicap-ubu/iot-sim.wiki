Once the **Cyber Shield** is active, IoT-Sim transforms from a standard simulator into a visual analytical tool. Instead of looking at raw numbers, you can rely on intuitive visual cues to understand the security state of your network in real-time.

## Connection Health Indicators
The most immediate feedback appears directly on the topology canvas. The connection line protected by the Cyber Shield acts as a "traffic light," changing color based on the AI's current verdict.

| Color | Status | Meaning |
| :--- | :--- | :--- |
| **🔵 Blue** | **Analyzing / Neutral** | The model is active and processing packets but has not yet accumulated enough data to form a confident verdict. This is common at the very start of a simulation. |
| **🟢 Green** | **Benign (Safe)** | The AI is confident that the traffic flow is normal. No threats are detected, and packets are allowed to flow freely. |
| **🔴 Red** | **Malicious (Attack)** | The AI has detected a pattern that matches a known attack. This indicates a high probability of malicious activity. |

> **Note:** In complex scenarios, you might see the indicator flicker between Green and Red. This happens when an attacker is mixing malicious packets with normal background traffic, causing the AI's confidence to fluctuate.

## Console Logs
If you need to know the exact numeric score, you can view the text logs.