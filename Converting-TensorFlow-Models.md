IoT-Sim runs entirely in the browser using **TensorFlow.js**. To use a custom AI model (trained in Python) within the simulator, you must convert it, include a processing script, and package it correctly.

## 1. Version Requirements
For the model to function correctly within the simulator's engine, strict version compatibility is required:

* **Training Framework:** The model **MUST** be trained using **TensorFlow 2.15.0**.
* **Compatibility:** Models trained with significantly older or newer versions may cause "Graph execution errors" or fail to load in the browser.

## 2. Converting the Model
Once trained, you must convert the Keras model (`.h5` or SavedModel) into the web-friendly JSON format.

### Install the Converter
```bash
pip install tensorflowjs==4.17.0
```

### Run Conversion
```bash
tensorflowjs_converter --input_format=keras /path/to/my_model.h5 /path/to/output_folder
```

This will generate:
* **`model.json`:** The topology and weights manifest.
* **`.bin` files:** The binary weight shards (`group1-shard1of1.bin`).

## 3. The Analysis Script

The simulator does not know how to interpret your model's raw output. You must provide a "bridge" script named `analyze.js`.
This file must contain a specific function that takes the packet features and the model's prediction, and returns a standardized result.
See: [[Writing the Analysis Script]] for the code template and API details.

## 4. Packaging

To import the model into IoT-Sim, you must compress all necessary files into a single archive.

**Required File Structure**

Create a ZIP file containing exactly these elements at the root (not inside a subfolder):

* `model.json`
* `*.bin` (All binary shard files)
* `analyze.js`

## 5. Importing into IoT-Sim

1. Open the simulator.
2. Go to **File > Import Models**.
3. Select your `.zip` file.


**Naming Convention**

The name that appears in the Cyber Shield selection menu will be the Name given to the model during its creation/conversion. Ensure your model has a descriptive name before converting it.