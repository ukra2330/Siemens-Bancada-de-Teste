# Siemens Multi-Variable PID Control System (Level, Pressure, Flow, Temperature)

This repository details the foundational engineering and documentation for an advanced closed-loop control application developed during the an industrial automation internship. The project centered on robust closed-loop control and operator interfacing using Siemens hardware and advanced networking.

## 🛡️ Note on Confidentiality and Project Status

This project strictly adheres to confidentiality clauses. All logic and configurations provided here are **abstracted and de-sensitized** from the actual application data.

**Project Status:** The entire control logic and HMI interface were fully **developed and simulated** using the Siemens software environment. Due to material delivery schedules, the application was tested against a simulated environment, including a virtual motor/pump circuit.

## ⚙️ Core Technical Focus and Connectivity

The core challenge involved designing a complex control system that manages multiple interconnected variables with networking capabilities:

* **Platform:** Siemens S7 PLC (Developed using the **TIA Portal** environment, as indicated by the `.ap19` file format).
* **Networking Application:** Implemented network applications, allowing the control station (PLC) to communicate with the test bench solely via network connection. This showcases competence in establishing robust **industrial network connectivity** for remote control and monitoring.
* **Control Challenge:** Management of four simultaneous Process Variables (PVs) with a critical interlock requirement.

### 1. Advanced PID Control Architecture and Interlocks

The system uses four PID controllers based on sensor feedback to adjust the process:

* **Primary Controlled Variables (Interlocked):** **Level, Pressure, and Flow.**
    * **Interlock Logic (Crucial Feature):** A PLC interlock ensures only **ONE** of these three loops can be selected for automatic control (manipulation via HMI) at any time, preventing conflicting commands.
* **Independent Variable (Manual Control):** **Temperature** control is handled independently, with the heating/cooling element actuated via digital signals.

### 2. Signal Integration and I/O Mapping

A high priority was given to managing and scaling industrial analog signals for accurate closed-loop control.

* **Analog Inputs (Process Feedback):** **4-20 mA signals** were received from the Pressure, Flow, Level, and Temperature sensors. The PLC was responsible for accurately **scaling** these raw values into engineering units.
* **Analog Output (Control Command):** The **PID controller output** (MV - Manipulated Variable) was translated into a **4-20 mA signal**. This signal served as the direct speed/actuation reference for the simulated pump motor and other control elements (e.g., control valve), demonstrating closed-loop control using proportional analog command.
* **Digital I/O:** **0-10V Digital Signals** were used for safety interlocks, pump start/stop commands, and actuator control.

### 3. Simulation Hardware and Components

The project utilized the following components in a simulated environment:

* **Sensors (Input):** Pressure Sensor, Flow (Caudal) Sensor, Water Level Sensor, Temperature Sensor.
* **Actuators (Output):** Motor/Pump (controlled via 4-20 mA), Electric Valve (controlled via 4-20 mA), Heating Element (Resistance / Controlled via 0-10 V).
* **Safety Hardware:** Independent Safety Valve (outside PLC control), Digital Safety Buttons.

### 4. HMI and Control Interface

* **Mode Selection:** The HMI provides the operator interface for selecting the active PID control mode (Auto-Level, Auto-Pressure, Auto-Flow, or Manual).
* **Parameter Control:** Allows the operator to adjust setpoints (SP) and provides full manual control of the heating element (resistance) and the pump circuit for setup and testing.
