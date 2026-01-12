The simulator interface is designed to be intuitive and is composed of two main areas: a floating **Menu Bar** and a scrollable **Canvas**.

## The Menu Bar
Located at the top of the screen, this bar organizes all application functionalities into five categories:

### File
Options related to data management:
* **New File:** Creates a new project, discarding the current one.
* **Open...:** Loads a previously saved project (`.yaml`) from your local device.
* **Import External Library:** Loads a custom JavaScript library containing commands, attacks, and interceptors.
* **Import Models:** Loads TensorFlow.js models for traffic analysis.
* **Save:** Exports the current project state to a `.yaml` file.

### Edit
Options for modifying the project history:
* **Undo:** Reverts the last change made to the topology.
* **Redo:** Restores a previously undone change.

### Insert
Options for adding nodes to the network:
* **Router:** Adds a router node to the center of the view.
* **Device:** Adds a device node (allows selecting between *IoT Device* or *Computer*).

### View
Options to customize the simulator visualization:
* **Language:** Switches the interface language (Supported: ES, EN, DE, FR, IT, PT).
* **High Contrast:** Enables a visual mode with higher contrast for accessibility.
* **Show Grid:** Toggles the background grid pattern on the canvas.
* **Zoom Controls:**
  * **Center:** Re-centers the view on the nodes.
  * **Reset Zoom:** Restores zoom level to 100%.
  * **Zoom In (+):** Increases magnification.
  * **Zoom Out (-):** Decreases magnification.

### Help
Information about the project:
* **Documentation:** Direct link to the project's GitHub Wiki and User Manual.
* **Examples:** Redirects to the repository folder containing pre-designed topologies, sample scripts and pre-trained models.
* **Source Code:** Links to the GitHub repository.
* **Simulator Version:** Displays the current version of the software.

## The Canvas
The central area is an infinite workspace where the network architecture is designed.

### Interaction
* **Right Click:** Opens a context menu at the cursor position to quickly insert nodes:
  * **Insert Router**
  * **Insert Device**
* **Drag & Drop:** Click and hold any node to move it around the network.
* **Selection:** Click on any node or connection to open its **Properties Panel** on the right side.