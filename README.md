<h1 align="center">🧠 Memory Game with PIC18F4520 </h1>

<p align="center">
  An interactive electronic memory game built with the <strong>PIC18F4520</strong> microcontroller, developed using <strong>MPLAB X IDE + XC8</strong> and simulated on the <strong>McLab2 board in PicSimLab</strong>.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

---

## Objective

Build an electronic memory game featuring:

- **Colored LEDs**
- **Push buttons for user input**
- **7-segment display**
- **Melodies/sounds with a buzzer**
- **LDR light sensor to start the game**

---

## Platform and Tools

- **Microcontroller:** PIC18F4520
- **IDE:** MPLAB X IDE
- **Compiler:** XC8
- **Simulator:** PicSimLab – McLab2 Board

---

## How the Game Works

### 1. Start
- The system remains in **standby mode**.
- The game starts **automatically** when the **LDR sensor detects low light** (e.g., covering the sensor).

### 2. Game Round
- The microcontroller generates a **random sequence** of LEDs, increasing in length/difficulty with each level.
- The player must **memorize and repeat** the sequence using buttons **RB0 to RB3**:
  - 🟢 **RB0:** Green
  - 🔴 **RB1:** Red
  - 🔵 **RB2:** Blue
  - 🟡 **RB3:** Yellow
- The system **validates the input** after each button press.

### 3. Validation
- **Correct:**
  - Level increases
  - 7-segment display updates
  - A new, longer sequence is generated
- **Wrong:**
  - Error sound plays on the buzzer
  - Game resets back to **level 0**

### 4. End of Game
- The game is won when the player successfully completes **Level 9**.
- The game automatically restarts for a new round.

---

## Components Used

| Component | Description |
| :--- | :--- |
| 🧠 **PIC18F4520** | Main microcontroller |
| 🟢🔴🔵🟡 **LEDs** | Visual output (RD0 to RD3) |
| 🎮 **Buttons (RB0–RB3)** | Player input |
| 🔢 **7-Segment Display** | Shows current level/score (0 to 9) |
| 🔊 **Buzzer** | Error and victory melodies |
| 🎚️ **Potentiometer** | Buzzer volume control |
| 🌑 **LDR Sensor** | Low-light start trigger |

---

## Project Images and GIFs

### Simulation in PicSimLab

*Elements used*  
![Game start with LDR](JogoPIC18F4520/PicSimLab-1.png)

*Starting the game by covering the LDR sensor*  
![LED sequence - Level 1](JogoPIC18F4520/PicSimLab-2.png)

*Generated sequence up to level 4*  
![LED sequence - Level 4](JogoPIC18F4520/PicSimLab-3.png)

---

### Project Configurations

*Connection and usage of the display to show the score*  
![7-segment display configuration](JogoPIC18F4520/ConfiguraçõesDisplay7.png)

*LEDs connected to pins RD0–RD3*  
![LEDs configuration](JogoPIC18F4520/ConfiguraçõesLeds.png)

*Buttons connected to pins RB0–RB3*  
![Buttons configuration](JogoPIC18F4520/ConfiguraçõesBotões.png)

*Buzzer for error and victory sounds*  
![Buzzer configuration](JogoPIC18F4520/ConfiguraçõesBuzzer.png)

*Buzzer volume adjusted by potentiometer*  
![Potentiometer volume control](JogoPIC18F4520/ConfiguraçõesPotenciômetro.png)

*LDR used to trigger the game start*  
![LDR sensor as trigger](JogoPIC18F4520/ConfiguraçõesLDR.png)

---

### Animations (GIFs)

*Board overview*  
![Animated LED sequence](JogoPIC18F4520/PicSimLab-4.gif)

*7-segment display updating the score after a correct answer*  
![Display updating score](JogoPIC18F4520/PicSimLab-5.gif)

---

## How to Run the Project

### Prerequisites
- [MPLAB X IDE](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide) installed
- [MPLAB XC8 Compiler](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers) installed
- [PicSimLab](https://github.com/lcgamboa/picsimlab) simulator installed

### Steps
1. Clone this repository:
   ```bash
   git clone [https://github.com/CarolineGrizante/MemoryGame-PIC18F4520.git](https://github.com/CarolineGrizante/MemoryGame-PIC18F4520.git)
   ```
2. Navigate to the project folder:
   ```bash
   cd MemoryGame-PIC18F4520
   ```
3. Open the project in **MPLAB X IDE** and build it using the **XC8** compiler to generate the `.hex` file.
4. Open **PicSimLab**, select the **McLab2** board with the **PIC18F4520** microcontroller.
5. Load the generated `.hex` file (`File` → `Load Hex`), then cover the LDR sensor to start playing!

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
