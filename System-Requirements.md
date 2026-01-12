Depending on how you intend to use **IoT-Sim**, the requirements vary. Please check the section that matches your needs.

## For End Users
To design networks and run simulations using the web interface, the requirements are minimal.

### Basic Usage
* **Internet Connection:** Required to load the web application.
* **Web Browser:** A modern web browser is required. We recommend **Chromium-based** browsers (Google Chrome, Microsoft Edge, Brave, etc.) for the best performance and compatibility.

### Advanced Usage (Custom Models & Libraries)
If you plan to create custom attack libraries or import your own AI models, you will need a local development environment to prepare the files before uploading them to the simulator:
* **Code Editor:** (VS Code) to write JavaScript scripts for custom commands/attacks.
* **Python:** Required to convert Keras models into a format compatible with the simulator.
* **TensorFlow.js Converter:** You must install the `tensorflowjs` library via pip:
    ```bash
    pip install tensorflowjs
    ```

## For Developers
If you want to clone the repository, run the simulator locally, or contribute to the source code, you must set up the following environment:

* **Git:** To clone the repository.
* **IDE:** Visual Studio Code is recommended.
* **Node.js:** Version `>=20.19.0`.
* **Angular CLI:** Required to build and serve the application:
    ```bash
    npm install -g @angular/cli@21
    ```
    > You can also use @latest to get the most recent version.
* **Project Dependencies:** Installed via npm inside the project folder:
    ```bash
    npm install
    ```