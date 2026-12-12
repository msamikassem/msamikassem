<h1 align="center">Hi, I'm Mohammed Kassem 👋</h1>

<p align="center">
  <b>Mechatronics student</b> · Embedded systems · Robotics · PCB design
</p>

<p align="center">
  <a href="https://linkedin.com/in/msamikassem">
    <img src="https://img.shields.io/badge/LinkedIn-msamikassem-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
</p>

---

I like building things from the board up: designing the PCB, writing the firmware, and making it move. Right now I'm focused on **embedded systems** and **robotics**: microcontrollers, sensors, real-time control and the hardware that ties them together.

- 🔧 Currently building **[Aerocore](https://github.com/msamikassem/Aerocore)**, a flight controller for 3" FPV drones, from schematic to flight firmware
- 📚 Learning control theory, state estimation and RTOS design
- 🤖 Interested in robotics, drones and anything that senses and reacts to the world

## Featured project

### [Aerocore](https://github.com/msamikassem/Aerocore): 3" FPV flight controller

A flight controller I designed and programmed myself, built around an **STM32F411** and a **BMI270** IMU on a 4-layer, 36×36 mm board.

| | |
|---|---|
| **Hardware** | 4-layer PCB in KiCad, 4S LiPo input, on-board 5 V buck + 3.3 V LDO, USB-C, ELRS receiver port |
| **Firmware** | Register-level C drivers on FreeRTOS, attitude EKF, cascaded angle/rate PID control, quad-X mixer |
| **Radio** | CRSF/ELRS receiver with CRC check, link-loss failsafe and telemetry back to the transmitter |
| **Tuning** | In-flight PID tuning from the radio, an autotune based on frequency-response measurement, and a 30 s flight recorder |

## Tools & technologies

<p>
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32">
  <img src="https://img.shields.io/badge/FreeRTOS-5C9A3B?style=flat-square&logoColor=white" alt="FreeRTOS">
  <img src="https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=flat-square&logo=arm&logoColor=white" alt="ARM Cortex-M">
  <img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" alt="KiCad">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
</p>

**Embedded:** SPI · UART · PWM · interrupts · USB CDC · sensor fusion  
**Hardware:** schematic capture · 4-layer PCB layout · power design · bring-up & debugging

---

<p align="center">
  <i>Always happy to talk about embedded systems, robotics or drones.</i>
</p>
