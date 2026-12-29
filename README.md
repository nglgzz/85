# 85 Keyboard

85-key ortholinear keyboard with left-side numpad.

<img alt="Big keyboard rev 1 picture" src="./pics/85.jpg" width="600px">

## Features

- **85 keys** - It's somewhere in between a full size keyboard and an 80%
  keyboard, not too many unnecessary keys, but it still has a numpad that is
  nice to use with CAD and can also double as a macro pad.
- **Ortholinear** - Because anything else feels weird to me by now.
- **Left side numpad** - Because when I use the numpad I'm also using the mouse
  a lot, and I might as well keep my hand on the mouse then.
- **Plate mount** - The switches (Cherry MX compatible) are mounted on a 1.5mm
  aluminum plate for extra rigidity.
- **Framework controller board** - Has great connectivity features. Adding a
  battery would make it work wireless and among other things it supports
  connecting to multiple devices at once.

<img alt="Big keyboard rev 1 open" src="./pics/85-open.jpg" width="600px">

## Project structure

- [Case](./case/README.md) - includes .3mf and .step files for 3D printing and
  modding. Two versions are available, top and bottom as whole pieces, or split
  in half to fit the print bed of a regular 3D printer.

- [PCB](./pcb) - Kicad project and generated gerber files for the PCB. Note that
  the PCB only wires the switch matrix, the rows and column pins need to then be
  handsoldered to the controller. The numpad is connected via mouse bites to the
  rest of the board, so it can be broken off and be used standalone, or removed
  from the rest of the keyboard.

- [Firmware](./firmware/README.md) - Fork of
  [Shaedil/zmk-config-fw-cb](https://github.com/Shaedil/zmk-config-fw-cb) but
  with the pinout and layout for this keyboard.

## Why?

I use my [42 Keyboard](../../nglgzz/42) for almost everything except gaming and
CAD. 42's design forces you to keep your hands on the home row and that doesn't
work well for these use cases.

For the longest time I used the cheapest keyboard I could find as my gaming/CAD
keyboard, but when it eventually broke, I decided to try build a replacement I
actually enjoy using.

## Resources

- [Framework controller board docs](https://github.com/FrameworkComputer/Framework-Wireless-Touchpad-Keyboard/tree/main/ControlBoard):
  Contains 3D models of the controller board, as well as schematics and pinout.

- [Minimal ZMK configuration for the Framework controller board](https://github.com/Shaedil/zmk-config-fw-cb):
  Based my configuration off of this repo, made the firmware setup
  straightforward.

## License

The hardware is covered by the [CERN-OHL-W](./LICENSE) (weakly reciprocal) license, while the
firmware is covered by the [MIT License](./firmware/LICENSE).
