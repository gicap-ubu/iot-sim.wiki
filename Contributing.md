Thank you for your interest in contributing to **IoT-Sim**! We welcome contributions from researchers, students, and developers to help make this tool more robust for the cybersecurity community.

This document provides guidelines for setting up your environment and submitting high-quality contributions.

## Getting Started

### Prerequisites
Before you begin, ensure you have the following installed on your machine:
* **Node.js:** v20.19.0 or higher.
* **Git:** Latest version.
* **IDE:** Visual Studio Code (recommended) with the *Angular Language Service* extension.

### Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/gicap-ubu/iot-sim.git
    cd iot-sim
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```
    > Note: This will install Angular CLI, TensorFlow.js, and Tailwind CSS locally.*

3.  **Run the development server:**
    ```bash
    npm run dev
    ```
    Navigate to `http://localhost:4200/`. The app will automatically reload if you change any source files.

## Development Workflow
We follow a standard **Feature Branch** workflow.

1.  **Create a Branch:** Never push directly to `main`. Create a branch for your specific task.
    ```bash
    git checkout -b feature/new-routing-algorithm
    # OR
    git checkout -b fix/canvas-rendering-bug
    ```

2.  **Coding Standards:**
    * **Strict Typing:** IoT-Sim relies heavily on TypeScript interfaces. Avoid using `any` unless interacting with non-typed external libraries.
    * **Architecture:** Follow the project directory structure.
    * **Style:** Follow the Angular Style Guide. We use Prettier for formatting.

3.  **Commit Messages:**
    Please follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
    * `feat: add support for MQTT protocol`
    * `fix: resolve latency calculation in traffic engine`
    * `docs: update API documentation for attackers`
    * `style: fix padding in sidebar`

## Submitting a Pull Request (PR)

1.  **Push your branch** to GitHub.
2.  **Open a Pull Request** against the `main` branch.
3.  **Description:**
    * Clearly describe **what** you changed and **why**.
    * **Screenshots:** Since IoT-Sim is a visual tool, include screenshots or GIFs demonstrating the new feature or fix.
4.  **Review:** A maintainer will review your code. Be open to feedback and discussion!

## Reporting Issues

If you find a bug but cannot fix it, please open an Issue on GitHub with:
* **Steps to reproduce** the error.
* **Browser** and **OS** version.
* A screenshot of the **Browser Console** (F12) showing any error logs.