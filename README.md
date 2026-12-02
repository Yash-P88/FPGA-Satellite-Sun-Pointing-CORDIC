# FPGA-Based Satellite Sun-Pointing System Using CORDIC Angle Estimation

**An FPGA-based satellite sun-angle estimation and solar-panel pointing system implemented using Verilog HDL.**

## 1. Overview

Satellite solar panels must maintain an appropriate orientation relative to the Sun to maximise the available solar energy. Accurate sun-angle estimation and appropriate pointing control are therefore important aspects of satellite attitude and power-management systems.

This project presents an FPGA-based satellite sun-pointing system that estimates the angular position of the Sun using an iterative **CORDIC (Coordinate Rotation Digital Computer)** algorithm and applies feedback-based corrections to the solar-panel orientation.

The system is implemented using Verilog HDL on the Digilent Nexys 4 DDR FPGA development board, featuring the Xilinx Artix-7 XC7A100T device.

The design integrates digital signal processing, fixed-point arithmetic, iterative angle estimation, filtering and feedback control into a hardware-oriented architecture.

## 2. Objectives

The primary objectives of this project are:

- Develop a hardware-based sun-angle estimation system using the CORDIC algorithm.
- Implement iterative CORDIC processing using Verilog HDL.
- Process sensor inputs using digital filtering techniques.
- Design a feedback controller for solar-panel pointing correction.
- Implement fixed-point arithmetic suitable for FPGA hardware.
- Demonstrate the system on an FPGA development board.

## 3. System Architecture

The proposed system consists of multiple processing stages that collectively estimate the Sun's angular position and determine the required panel correction.

### Functional Blocks

| Block | Function |
|---|---|
| Sensor Input | Provides two-dimensional sensor components (X, Y). |
| Moving Average Filter | Reduces variations in incoming sensor measurements. |
| Sun Visibility Detection | Determines whether the Sun is sufficiently visible. |
| CORDIC Angle Estimator | Computes the angular position using iterative vectoring. |
| Pointing Controller | Calculates the required panel correction. |
| Output Interface | Indicates the pointing direction using FPGA LEDs. |

The processing stages operate sequentially, with the controller using the estimated angular error to update the panel's pointing position.

## 4. Hardware Platform

The project is implemented on the Digilent Nexys 4 DDR development board.

| Parameter | Specification |
|---|---|
| Development Board | Digilent Nexys 4 DDR |
| FPGA Family | Xilinx Artix-7 |
| FPGA Device | XC7A100T-1CSG324C |
| Hardware Description Language | Verilog HDL |
| Development Environment | Xilinx Vivado |
| Demonstration Interface | On-board LEDs and switches |

## 5. Technical Implementation

### 5.1 Sensor Data Processing

The system receives two-dimensional sensor components represented by X and Y values.

These components are processed to obtain a filtered representation of the sensor measurements before being supplied to the subsequent processing stages.

### 5.2 Moving Average Filter

A four-sample moving average filter is implemented to reduce variations in the sensor measurements.

For an input sequence x[n], the filtered output is:

$$
y[n]=\frac{1}{4}\sum_{k=0}^{3}x[n-k]
$$

The filter uses a window length of four samples. The first three outputs are considered invalid until the filter window is filled.

### 5.3 Sun Visibility Detection

A visibility threshold is used to determine whether the filtered sensor magnitude is sufficient for reliable angle estimation.

The configured visibility threshold is:

$$
\mathrm{VIS\_THRESH} = 400\ \mathrm{LSB}
$$

This prevents insufficient sensor signals from being treated as valid Sun measurements.

### 5.4 CORDIC Angle Estimation

The CORDIC algorithm is used to estimate the angular position of the Sun from the two-dimensional sensor components.

The implementation uses an iterative vectoring architecture, performing one iteration per clock cycle.

The algorithm progressively rotates the input vector towards the X-axis while accumulating the corresponding angular rotations.

The estimated angle is obtained from the accumulated angular values.

Key implementation characteristics:

- Iterative CORDIC architecture.
- Fixed-point arithmetic.
- Arithmetic right shifts.
- Quadrant correction.
- Configurable iteration count.
- Hardware-oriented angle accumulation.

### 5.5 Pointing Controller

The estimated angular error is supplied to a feedback controller, which determines the correction required to align the panel towards the Sun.

The controller uses a correction factor:

$$
\alpha=0.25
$$

The initial panel angle is configured to 0°, and the locking threshold is configured to 1°.

The system indicates successful alignment when the angular error satisfies the configured locking condition.

### 5.6 FPGA Output

A one-hot LED pointer is used to demonstrate the pointing direction on the Nexys 4 DDR development board.

This provides a visual representation of the controller's response during hardware operation.

## 6. Design Parameters

| Parameter | Configuration |
|---|---:|
| Sensor input width | 12-bit signed |
| Moving average filter length | 4 |
| Sun visibility threshold | 400 LSB |
| CORDIC gain constant | 1.646760258121 |
| Guard scale | 16 |
| Controller correction factor | 0.25 |
| Initial panel angle | 0° |
| Locking threshold | 1° |

The sensor data is represented using a 12-bit signed format for each component.

## 7. Applications

The concepts demonstrated in this project are relevant to:

- Satellite solar-panel pointing systems.
- FPGA-based signal processing.
- Embedded control systems.
- Digital angle estimation.
- Aerospace instrumentation.
- Hardware acceleration of mathematical algorithms.

This project is an FPGA-based educational prototype and does not represent a complete flight-qualified satellite attitude-control system.

## 8. Interactive Visual Demonstration

An interactive web-based visualisation has been developed to demonstrate the operation of the satellite sun-pointing system. It provides a graphical representation of the system's behaviour across different sensor scenarios.

The visual demonstration includes:

- **Satellite Pointing Animation:** Visual representation of the Sun direction and solar-panel orientation as the controller operates.
- **Scenario Selection:** Ability to explore all eight predefined sensor scenarios.
- **Real-Time Playback:** Step-by-step playback of sensor samples to observe the system's response.
- **Angle Estimation Plots:** Graphical comparison of the actual Sun angle and the CORDIC-estimated angle.
- **Controller Response:** Visualisation of angular error, panel correction and alignment status.
- **Sensor Magnitude Monitoring:** Observation of filtered sensor magnitude relative to the Sun visibility threshold.

The website serves as a visual companion to the FPGA implementation, making the internal processing stages, angle estimation and feedback-control behaviour easier to understand and analyse.

## 9. Future Scope

Potential improvements and extensions include:

- Integration with physical Sun sensors.
- Implementation of motor-based solar-panel positioning.
- Extension to multi-axis pointing control.
- Optimisation of CORDIC latency and FPGA resource utilisation.
- Integration with additional attitude-estimation sensors.
- Hardware-in-the-loop implementation.

## 10. Author

**Yash 47**
