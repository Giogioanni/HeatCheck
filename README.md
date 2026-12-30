# CC3220S Thermostat

A simple thermostat that runs on a TI CC3220S LaunchPad, written in C.

It reads the room temperature and compares it to the temperature you set. If the room is too cold, the heat turns on. There's no real heater, so an LED stands in for it.

## How it works

- One button raises the set temperature and the other lowers it. It starts at 20°C and goes from 0 to 99.
- LED on means the heat is on. LED off means the room is warm enough.
- A timer runs a small task scheduler:
  - every 200 ms: check the buttons
  - every 500 ms: read the temperature
  - every second: update the LED and send a status line

The status line goes to your computer over serial (115200 baud) and looks like this:

```
<22,24,1,0035>
```

That's the room temperature, the set temperature, heat on (1) or off (0), and seconds running.

## What's in here

- `Temperature Sensor Project` - the thermostat. The code is in `gpiointerrupt.c`.
- `GPIO InputOutput Project` - a smaller program that controls the LED from your keyboard. Type `O` to turn the LED on and `F` to turn it off. The code is in `uart2echo.c`.

## Run it

You need a CC3220S-LAUNCHXL board with a TMP116, TMP11X or TMP006 temperature sensor, Code Composer Studio, and the SimpleLink CC32xx SDK.

1. In Code Composer Studio, import TI's `gpiointerrupt` example for this board.
2. Replace its `gpiointerrupt.c` and `gpiointerrupt.syscfg` with the ones here.
3. Build it and flash it to the board.
4. Open a serial terminal at 115200 baud to see the readings.

Both projects are built on TI's SDK examples.
