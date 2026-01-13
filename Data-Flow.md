In IoT-Sim, data flow is not strictly linear; it functions as a continuous feedback loop between the **Network Simulation** and the **Artificial Intelligence Engine**.

Below is the detailed journey of information through the four critical phases of the system: **Generation**, **Transmission**, **Inference**, and **Reaction**.

## 1. Generation Phase (User Space -> Kernel)
It begins when the user interacts with the interface or when an automated script executes.

1.  **Trigger:** The user selects a command or the `PhantomAttacker` initiates an attack cycle.
2.  **Script Execution:** The `ScriptExecutor` service invokes the corresponding JS function.
3.  **Packet Construction:** The script returns a `Packet` object (or a list of them) containing raw data:
4.  **Injection:** This object is passed to the **Network Kernel**, which validates it and places it in the source node's output queue.

## 2. Transmission Phase (Kernel -> Network)
The Kernel moves the packet through the virtual topology. This is where network physics are simulated.

1.  **Routing:** The source node queries its ARP table and determines which interface to use for exit.
2.  **Latency Calculation:** The `Connection` object calculates the arrival time.
3.  **Transit:** The packet enters an "In Flight" state. Visually, this is rendered as a dot traveling along the cable on the Canvas.

## 3. The AI Pipeline (Network -> CyberShield)
If the destination node (or an intermediate router) has **CyberShield** enabled, the flow branches. The original packet continues its path, but a *copy* is sent to the analysis engine.

This process is critical and happens in milliseconds within the browser:

### A. Feature Extraction
The AI model does not understand JSON objects; it only understands numbers. The `analyze.js` file converts the packet into a numerical vector.

### B. Inference (TensorFlow.js)
1.  The tensor enters the model loaded in the GPU.
2.  The neural network processes the weights and biases.
3.  **Output:** The model outputs a probability.

### C. Visual Feedback
The inference result is sent back to the **Network Service**:
* If `Probability > Threshold`: The connection turns **RED**.
* If `Probability < Threshold`: The connection turns **GREEN**.

## 4. Reaction Phase (Network -> User Space)
Finally, the packet reaches its destination.

1.  **Arrival:** The Kernel detects that `Time_Now >= Time_Arrival`.
2.  **Delivery:** The packet is delivered to the `receive()` method of the destination node.
3.  **Interception:** The node checks if an `intcp` script is assigned.
    * **If it exists:** The user's code is executed, passing the packet as an argument. The user can decide to reply or drop it.
    * **If it does not exist:** The packet is silently dropped.