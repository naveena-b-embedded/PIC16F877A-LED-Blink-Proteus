# PIC16F877A LED Blink using HI-TECH C, Proteus and Real Hardware

![MCU](https://img.shields.io/badge/MCU-PIC16F877A-blue) ![IDE](https://img.shields.io/badge/IDE-MPLAB%20IDE%20v8.92-red) ![Compiler](https://img.shields.io/badge/Compiler-HI--TECH%20C%209.83-orange) ![Simulator](https://img.shields.io/badge/Simulator-Proteus%208-green) ![Programmer](https://img.shields.io/badge/Programmer-XGecu%20TL866II--Plus-purple) ![Language](https://img.shields.io/badge/Language-Embedded%20C-lightgrey)

## Project Overview

This project blinks an **LED** on the **PIC16F877A** microcontroller. The LED on pin **RB0** stays ON for 500 ms and OFF for 500 ms, which gives a blink rate of 1 Hz. The code is written in **Embedded C**, compiled with the **HI-TECH C compiler (PICC 9.83)** inside **MPLAB IDE v8.92**, and simulated in **Proteus 8 Professional**. The same HEX file is then burned into a real PIC16F877A with an **XGecu TL866II-Plus** programmer and tested on a breadboard.

This was my first PIC project. It covers the full workflow: writing the code, building the HEX file, simulating it in Proteus, programming a real chip, and testing the hardware.

## Key Features

- Blinks an LED on pin RB0 with 500 ms ON and 500 ms OFF
- Accurate delays with `__delay_ms()` and a 4 MHz crystal
- Configuration bits set inside the code with `__CONFIG` (word `0x3F71`)
- The same HEX file works in Proteus and on real hardware
- Programmed on a real chip with the XGecu Pro (Xgpro) software
- Includes a simulation demo video and a hardware demo video
- Uses only 0.6% of the program memory of the PIC16F877A

## Components Required

### Simulation (Proteus)

| Component                       | Value      | Quantity |
| ------------------------------- | ---------- | -------- |
| PIC16F877A microcontroller (U1) | -          | 1        |
| LED (D1)                        | LED-PURPLE | 1        |
| Resistor R1                     | 330 ohm    | 1        |
| Ground terminal                 | -          | 1        |

### Real Hardware (Breadboard)

| Component                     | Value                | Quantity |
| ----------------------------- | -------------------- | -------- |
| PIC16F877A (DIP-40)           | -                    | 1        |
| Crystal                       | 4 MHz                | 1        |
| Ceramic capacitors            | 22 pF (crystal load) | 2        |
| LED                           | Green                | 1        |
| Resistor (LED)                | 330 ohm              | 1        |
| Resistor (MCLR pull-up)       | 10k                  | 1        |
| Breadboard and jumper wires   | -                    | -        |
| 5V regulated supply           | -                    | 1        |
| XGecu TL866II-Plus programmer | -                    | 1        |

### Circuit Diagram

The circuit is drawn in Proteus 8. The LED is connected to RB0 through a 330 ohm resistor.

[![Proteus Circuit](PIC_Proteus_LEDOFF.png)](PIC_Proteus_LEDOFF.png)

### Pin Connections

| Part     | Pin                     | PIC Pin | PIC Port Pin |
| -------- | ----------------------- | ------- | ------------ |
| LED (D1) | Anode, through R1 (330) | 33      | RB0          |
| LED (D1) | Cathode                 | -       | GND          |
| Crystal  | OSC1 and OSC2           | 13, 14  | OSC1, OSC2   |
| MCLR     | Through 10k to VCC      | 1       | MCLR         |
| Power    | VDD                     | 11, 32  | +5V          |
| Ground   | VSS                     | 12, 31  | GND          |

Each side of the crystal goes to GND through a 22 pF capacitor. The LED current is about (5 V - 2 V) / 330 ohm = 9 mA, which is safe for a PIC pin.

In Proteus, the crystal and the MCLR pull-up are not needed, because the clock comes from the **Processor Clock Frequency** property. They are only needed on real hardware.

## Source Code

The complete program is in the file `LED_blink.c`.

```c
#include <htc.h>

#define _XTAL_FREQ 4000000      // 4 MHz, must match the crystal / Proteus clock

// Same config as the keypad door lock project (config word 0x3F71)
__CONFIG(FOSC_XT & WDTE_OFF & PWRTE_ON & BOREN_ON & LVP_OFF & CPD_OFF & WRT_OFF & CP_OFF);

void main(void)
{
    TRISB0 = 0;                 // RB0 as output
    RB0 = 0;                    // LED off at start

    while (1)
    {
        RB0 = 1;                // LED ON
        __delay_ms(500);
        RB0 = 0;                // LED OFF
        __delay_ms(500);
    }
}
```

## Setup Process

### Step 1: Write the Code in MPLAB IDE

Create a project for the **PIC16F877A** with the **HI-TECH Universal ToolSuite**, add a new C file, paste the program in it, and save it as `LED_blink.c` in the project folder.

[![MPLAB C File](PIC_MPLAB_Programfile.png)](PIC_MPLAB_Programfile.png)

### Step 2: Build the Project

Click **Project → Build All**. The Output window should end with `Build successful!`. The build creates the HEX file `LED_Blink.hex` in the project folder.

[![MPLAB Build](MPLAB_Build.png)](MPLAB_Build.png)

**Build result (HI-TECH C 9.83, Lite mode):**

| Memory        | Used     | Available  | Percentage |
| ------------- | -------- | ---------- | ---------- |
| Program space | 50 words | 8192 words | 0.6%       |
| Data space    | 5 bytes  | 368 bytes  | 1.4%       |

### Step 3: Load the HEX File in Proteus

Double-click the PIC16F877A in Proteus, click the folder icon next to **Program File**, and select the HEX file.

[![Select HEX File](PIC_Proteus_hex.png)](PIC_Proteus_hex.png)

Then set the following properties:

| Property                   | Value           |
| -------------------------- | --------------- |
| Program File               | `LED_Blink.hex` |
| Processor Clock Frequency  | 4MHz            |
| Program Configuration Word | 0x3F71          |

### Step 4: Run the Simulation

Click the **Play** button at the bottom left of Proteus. The LED D1 blinks once every second.

### Step 5: Select the Device in Xgpro

Connect the TL866II-Plus to the PC with the USB cable and open **Xgpro**. Click **Select IC**, search for **PIC16F877A**, and choose **PIC16F877A @DIP40** under Microchip MPU.

[![Select IC](PIC_Select_IC.png)](PIC_Select_IC.png)

Place the PIC16F877A in the ZIF socket of the programmer. Use the "Location in Socket" picture in the programming window to check the position.

[![Programmer](Programmer.jpeg)](Programmer.jpeg)

### Step 6: Load the HEX File in Xgpro

Click **File → Load**, select `LED_Blink.hex` and choose the **INTEL HEX** file format.

[![Load HEX](PIC_EEPROM_xg.png)](PIC_EEPROM_xg.png)

### Step 7: Check the Configuration Word

Open the **Config** tab. The ticked bits are LVP, /PWRTEN, WDTEN and FOSC1. In Xgpro a ticked bit is programmed as 0, so this means XT oscillator, watchdog off, power-up timer on and low-voltage programming off.

[![Config Word](PIC_CONFIG_xg.png)](PIC_CONFIG_xg.png)

### Step 8: Program the Chip

Click **PROG.** In the Chip Program window keep **FLASH**, **Config** and **User ID** ticked, and keep **Pin Detect**, **Check ID**, **Erase before** and **Verify after** enabled. Then click **Program**.

[![Programming](PIC_Pro_Loading.png)](PIC_Pro_Loading.png)

Wait until the log shows `Programming ...Succeeded`.

[![Programming Succeeded](PIC_Program.png)](PIC_Program.png)

### Step 9: Test on the Breadboard

Take the chip out of the programmer, place it on the breadboard with the crystal, capacitors, MCLR resistor and LED circuit, and switch on the 5V supply. The LED starts blinking.

## Output

| Time           | RB0  | LED |
| -------------- | ---- | --- |
| Power on       | LOW  | OFF |
| 0 to 500 ms    | HIGH | ON  |
| 500 to 1000 ms | LOW  | OFF |

The cycle then repeats every 1 second.

### Simulation: LED OFF

[![Proteus LED OFF](PIC_Proteus_LEDOFF.png)](PIC_Proteus_LEDOFF.png)

### Simulation: LED ON

[![Proteus LED ON](PIC_Proteus_LEDON.png)](PIC_Proteus_LEDON.png)

### Hardware: LED ON

[![Hardware LED ON](Hardware_setup_LEDON.jpeg)](Hardware_setup_LEDON.jpeg)

### Hardware: LED OFF

[![Hardware LED OFF](Hardware_setup_LEDOFF.jpeg)](Hardware_setup_LEDOFF.jpeg)

## Demo Videos

| Video            | What it shows                                                                                                                  | Link                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| Simulation video | The LED D1 blinking in Proteus (ON for 500 ms, OFF for 500 ms) with the HEX file loaded and the clock set to 4MHz.             | [Watch the simulation demo](https://drive.google.com/file/d/1a9IJH_sXGNE92pq8aiuphq33XMMJM1zg/view?usp=drivesdk) |
| Hardware video   | The real PIC16F877A on the breadboard, programmed with the XGecu TL866II-Plus, blinking the green LED on RB0 with a 5V supply. | [Watch the hardware demo](https://drive.google.com/file/d/1YJ24BHQVHJqBMSn3bPsFji6qd0Get6hF/view?usp=drivesdk)   |

## How It Works

1. At start-up, `TRISB0 = 0` sets RB0 as an output, and `RB0 = 0` keeps the LED OFF.
2. The program enters an infinite `while (1)` loop.
3. In each round, RB0 is set HIGH and the LED turns ON.
4. `__delay_ms(500)` waits for 500 ms.
5. RB0 is set LOW and the LED turns OFF.
6. `__delay_ms(500)` waits for another 500 ms, and the loop starts again.

```
RB0 = 1 → wait 500 ms → RB0 = 0 → wait 500 ms → repeat
```

## How to Run

1. Install **MPLAB IDE v8.92** and the **HI-TECH C compiler (PICC 9.83)**.
2. Install **Proteus 8 Professional**.
3. Download or clone this repository.
4. Open `LED_blink.c` in MPLAB IDE, create a project for the PIC16F877A, and build it to create the HEX file.
5. In Proteus, draw the circuit shown in the Circuit Diagram section, using the pin connections table.
6. Double-click the PIC16F877A and set the Program File, clock frequency and configuration word as in Step 3.
7. Click **Play** to see the LED blink.
8. For real hardware, follow Steps 5 to 9 to program the chip and test it on a breadboard.

## Important Notes

### Clock Frequency

The Processor Clock Frequency in Proteus must be **4MHz**, the same value as `_XTAL_FREQ` in the code and the same as the crystal on the breadboard. If the values differ, the blink time will be wrong.

### Configuration Bits

The code sets the XT oscillator, watchdog timer off, power-up timer on, brown-out reset on, and low-voltage programming off. In Proteus, the Program Configuration Word 0x3F71 matches these settings. The watchdog must stay off, because the program never clears it, and an active watchdog would keep resetting the chip.

### Config Word Shown as 0xFF71 in Xgpro

Xgpro shows the configuration word as `0xFF71`. The PIC16F877A config word has only 14 bits, and Xgpro fills the two unused upper bits with 1. The real value is the same `0x3F71`.

### Compiler Warning in Lite Mode

The build shows the warning `(1273) Omniscient Code Generation not available in Lite mode`. It only means that the free version of the compiler does not optimise the code as much as the PRO version. The program works correctly.

### Real Hardware

The chip is programmed in the ZIF socket of the programmer and then moved to the breadboard. MCLR must be pulled up to VCC through a resistor, otherwise the chip may reset by itself.

## Technologies and Concepts

- PIC16F877A microcontroller
- Embedded C with HI-TECH C (PICC)
- MPLAB IDE v8.92
- Proteus 8 circuit simulation
- GPIO output with the TRISB register
- Software delay with `__delay_ms()`
- Configuration bits and the 4 MHz XT oscillator
- Programming a chip with the XGecu TL866II-Plus and Xgpro

## Future Improvements

- Blink the LED with a Timer0 interrupt instead of a delay loop
- Add a push button to start, stop or change the blink speed
- Blink several LEDs on PORTB in a running pattern
- Program the chip in-circuit with a PICkit instead of removing it from the board
