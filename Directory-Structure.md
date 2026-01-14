The IoT-Sim source code is organized following **Angular** best practices and the **Clean Architecture** design pattern, separating responsibilities into distinct layers.

Below is the detailed structure of the project directory.

## Root Application Files
At the root of the project directory, you will find the main configuration files and other resources.

* **`resources/`**: Auxiliary directory for running examples on simulator.
* **`LICENSE`**: Legal document specifying the terms under which the source code can be used and distributed.
* **`README.md`**: Main documentation entry point.
* **`angular.json`**: Angular CLI workspace configuration, defining build settings, asset paths, and global styles.
* **`package.json`**: Project dependencies definition (Angular Core, TensorFlow.js, Tailwind) and npm execution scripts.
* **`tsconfig.json`**: Strict TypeScript configuration rules for typing and compilation options to ensure code quality.

## Application Architecture
The core application logic resides within `src/app/`. The structure is modularized to separate business logic, data presentation, and navigation flow.

### `assets/i18n/` (Internationalization)
Contains the translation files to support multiple languages within the interface.

### `components/` (Presentation Layer)
This directory contains the visual Angular components responsible for rendering the simulation interface.

* **`canvas/`**: The interactive drawing area where the network topology is visualized and manipulated.
* **`connection/`**: Visual representation of the links (cables) connecting the nodes.
* **`node/`**: The visual component representing individual network devices (routers, PCs) on the canvas.
* **`menu-bar/`**: The top navigation bar containing global controls and settings.
* **`ui/`**: A library of reusable, primitive UI elements (Buttons, Inputs, Dialogs) based on **Spartan Ng**.

### `models/` (Data Definitions)
Contains class definitions and interfaces that ensure strict typing and data consistency throughout the application.

* **`connection.ts`**: Defines the properties of a network link, including source/target nodes, bandwidth, latency simulation parameters, and visual status.
* **`cyber-shield.ts`**: Type definitions for the AI defense system, including interfaces for model prediction results, threat confidence scores, and anomaly detection logs.
* **`device.ts`**: Represents standard end-devices. Defines specific logic for processing application-layer data.
* **`flow-generator.ts`**: Configuration interface for automated traffic generation.
* **`flow-interceptor.ts`**: Defines the structure for modules capable of inspecting packets.
* **`network.ts`**: Represents the complete network topology state. It aggregates lists of nodes and connections, serving as the main object for serialization.
* **`node.ts`**: The **Abstract Base Class** for all network entities. Defines universal properties like and abstract methods for packet handling.
* **`packet.ts`**: The fundamental unit of simulation. Defines the data structure for network packets, including protocol headers (TCP/UDP), payload, and traversal metadata.
* **`phantom-attacker.ts`**: Model for the automated adversary agent. Defines the state and configuration for scripted attacks.
* **`position.ts`**: A lightweight interface defining 2D coordinates `(x, y)` used for rendering nodes on the canvas.
* **`router.ts`**: Specialized node implementation capable of packet forwarding between different subnets and managing routing tables.

### Routing & Security
These folders handle complex navigation logic and route protection.

* **`routes/`**: specific feature route definitions.
* **`guards/`**: Route guards to protect specific paths.
* **`resolvers/`**: Data resolvers that pre-fetch necessary data before a route is activated.

### `services/` (Simulation Kernel & Logic)
This directory contains **Singleton Services** that maintain the simulation state and business logic, independent of the view.

* **`config.service.ts`**: Centralizes global application settings, environment variables, and user preferences.
* **`library.service.ts`**: Manages the registry of executable scripts. It handles the loading of user-defined code snippets for the nodes.
* **`models.service.ts`**: Responsible for the lifecycle of **TensorFlow.js** models. It handles loading, caching, and serving the AI models used for threat detection.
* **`network.service.ts`**: **The Topology Manager**. Acts as the single source of truth for the graph structure, maintaining the list of active nodes and connections.
* **`state.service.ts`**: Orchestrates the global reactive state of the application.

### `utils/` (Helpers)
Contains pure utility functions and shared logic that do not depend on Angular's state or dependency injection.