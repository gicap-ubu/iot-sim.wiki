This guide details how to set up the development environment for **IoT-Sim**.

## 1. Cloning the Repository
First, clone the source code from GitHub to your local machine:

```bash
git clone [https://github.com/gicap-ubu/iot-sim.git](https://github.com/gicap-ubu/iot-sim.git)
cd iot-sim
```

## 2. IoT-Sim Setup
The simulator is a Single Page Application (SPA) built with Angular.

### Prerequisites
* **Node.js**: Version >=20.19.0.
* **Angular CLI**: Install globally via npm (Version 21+ recommended):
  ```bash
  npm install -g @angular/cli@21
  ```
  > You can also use `@latest` to get the most recent version.

### Install Dependencies
```bash
npm install
```
This command installs all necessary libraries defined in `package.json`.

## 3. Running the Simulator
To start the development server:
```bash
npm run dev
```
Once compiled, open your browser and navigate to: [http://localhost:4200](http://localhost:4200)

## 4. Building for Production
To generate the final static files for deployment:
```bash
npm run build
```
The output files will be stored in the `dist/` directory, ready to be deployed on any web server.