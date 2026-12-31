# HeatCheck: A Thermostat in C

A basic thermostat for the TI CC3220S LaunchPad. It reads the room temperature, compares it to the one you set, and turns the heat on or off. An LED stands in for the heater.

Two buttons change the set temperature, anywhere from 0 to 99°C. Every second it sends a line like this to your computer:

```
<22,24,1,0035>
```

That's the room temperature, the set temperature, heat on (1) or off (0), and how many seconds it's been running.

## How the code works

A small scheduler runs everything. It checks the buttons every 200 ms, reads the temperature every 500 ms, and updates the heat every second. Each of those is a function pointer in a struct with its own timer.

The buttons use interrupts, so the board notices a press right away and handles it on the next check. The temperature comes in from an I2C sensor as raw bytes, and some bit shifting turns it into degrees.

The thermostat is in `Temperature Sensor Project/gpiointerrupt.c`. There's also a smaller program, `GPIO InputOutput Project/uart2echo.c`, that turns the LED on and off from your keyboard with `O` and `F`.

## Running it

You need the CC3220S-LAUNCHXL board with a TMP11X, TMP116 or TMP006 sensor, plus Code Composer Studio and the SimpleLink CC32xx SDK.

1. In Code Composer Studio, import TI's `gpiointerrupt` example for this board.
2. Replace its `gpiointerrupt.c` and `gpiointerrupt.syscfg` with the ones here.
3. Build it and flash it to the board.
4. Open a serial terminal at 115200 baud. The set temperature starts at 20°C.

This is built on example code from TI's SimpleLink SDK.
