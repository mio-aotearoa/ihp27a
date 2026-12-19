<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Explain how your project works

## How to test

Explain how to use your project

## Analog pins (SDR)

This project uses three analog pins of the Tiny Tapeout IHP shuttle for a
software defined radio (SDR) front end.

| Pin   | Name   | Function                                  |
| ----- | ------ | ----------------------------------------- |
| ua[0] | RF_IN  | Radio frequency input from the antenna    |
| ua[1] | I_OUT  | In-phase baseband output to the ADC       |
| ua[2] | Q_OUT  | Quadrature baseband output to the ADC     |

`analog_pins: 3` is set in `info.yaml`. The other analog pins `ua[3]` to
`ua[5]` are not connected.

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
