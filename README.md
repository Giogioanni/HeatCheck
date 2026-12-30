# HeatCheck: A Thermostat in C

## Overview

HeatCheck is a basic thermostat written in C for the TI CC3220S-LAUNCHXL LaunchPad. It reads the room temperature, compares it to the one you set, and turns the heat on or off. An LED stands in for the heater.

## Features

* **Temperature Sensing:** Reads the room temperature from an I2C sensor (TMP11X, TMP116, or TMP006).
* **Set-Point Adjustment:** Two buttons raise or lower the set temperature, from 0 to 99°C.
* **Heat Control (LED Simulation):** The LED turns on when the room is colder than the set temperature.
* **UART Communication:** Sends the temperature, set-point, heat status, and elapsed time to your computer every second.
* **Task Scheduling:** A simple scheduler checks the buttons every 200 ms, reads the temperature every 500 ms, and updates the heat every second.
* **Interrupt-Driven Input:** Button presses are handled with GPIO interrupts.

## C Concepts Used

* Structs and function pointers (the task scheduler)
* Enums and state machines (buttons, sensor, and heat)
* Interrupts and callbacks (the buttons), and a `volatile` flag (the timer)
* Bit shifting (turning the raw sensor bytes into a temperature)

## Code Structure

* `Temperature Sensor Project/gpiointerrupt.c`: The thermostat. Has the setup, task scheduler, temperature reading, and heat control.
* `Temperature Sensor Project/main_nortos.c`: Starts the program.
* `GPIO InputOutput Project/uart2echo.c`: A smaller program that controls the LED from your keyboard. Type `O` for on and `F` for off.

## Hardware Requirements

* Texas Instruments CC3220S-LAUNCHXL LaunchPad
* I2C temperature sensor (TMP11X, TMP116, or TMP006)

## Software Requirements

* Texas Instruments SimpleLink CC32xx SDK
* TI Code Composer Studio

## Setup

1. In Code Composer Studio, import TI's `gpiointerrupt` example for this board.
2. Replace its `gpiointerrupt.c` and `gpiointerrupt.syscfg` with the ones here.
3. Build it and flash it to the LaunchPad.

## Usage

1. Open a serial terminal at 115200 baud.
2. Use the buttons to raise or lower the set temperature. It starts at 20°C.
3. Watch the LED and the readings, which look like this:

```
<22,24,1,0035>
```

That's the room temperature, the set-point, heat on (1) or off (0), and seconds running.

## Possible Additions

* PID control
* An LCD display
* Wi-Fi, which the CC3220S supports

## Acknowledgments

* Texas Instruments for the SimpleLink SDK and the example code this is built on.
