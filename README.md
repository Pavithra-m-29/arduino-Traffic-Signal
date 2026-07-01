# Arduino Traffic Light Controller

## Project Overview
This project demonstrates a standard **Traffic Light Control System** simulated using an **Arduino Uno** in **Proteus 8 Professional**. The system sequentially controls three LEDs (Red, Yellow, and Green) to mimic a real-world traffic signal system using timed delays.

## Components Used
* **Arduino Uno** (Microcontroller)
* **LED-RED (D1)** (Traffic Stop Signal)
* **LED-YELLOW (D2)** (Traffic Ready/Caution Signal)
* **LED-GREEN (D3)** (Traffic Go Signal)
* **Proteus 8 Professional** (Simulation Platform)

## Circuit Connections

| Component / LED | Arduino Pin | Description |
| :--- | :--- | :--- |
| **LED-RED (D1)** | D7 | Stop Signal |
| **LED-YELLOW (D2)** | D8 | Caution / Ready Signal |
| **LED-GREEN (D3)** | D9 | Go Signal |

*Note: All LEDs have their cathode terminals connected to the common Ground (GND).*

---

## Features
* **Automated Sequential Switching:** Automatically cycles through Red $\rightarrow$ Green $\rightarrow$ Yellow $\rightarrow$ Red sequences just like real traffic junctions.
* **Customizable Timing:** The delay for each light interval can be easily adjusted within the source code.
* **Lightweight Logic:** Uses basic digital output programming, making it ideal for beginners learning embedded systems.

## Software Requirements
* **Arduino IDE** (For writing and compiling the C++ control code)
* **Proteus 8 Professional** (For circuit layout and real-time simulation)

## How to Run the Simulation
1. Clone or download this project repository.
2. Open the control code file (`.ino`) in the **Arduino IDE**.
3. Compile the code and generate the binary file by selecting `Sketch` -> `Export Compiled Binary`.
4. Open the project schematic in **Proteus 8 Professional**.
5. Double-click the **Arduino Uno** board, click the folder icon under `Program File`, and select the generated `.hex` file.
6. Click the **Play / Run** button at the bottom-left corner of the Proteus window to start the traffic sequence.

## Simulation Preview
Below is the circuit setup capture during simulation:

<img width="1920" height="1080" alt="Screenshot 2026-07-01 075833" src="https://github.com/user-attachments/assets/999b55b7-e7dc-4949-baae-fcca91dfb79c" />


## Author
**Pavithra M**
