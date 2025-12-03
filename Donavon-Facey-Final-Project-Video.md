# Overview

This page provide's an overview of Donavon Facey's contribution to the AESD Final Project Programmable Logic Seven Segment Display.

# Video Outline
See [Here](https://youtu.be/mRNmJ0TTZgA).

The video demonstrates:
* Booting of Hardware Platform and init script of uptimeclock executable starting.
* Pkill of uptimeclock process causing the display to freeze.
* Kernel oops also causing the display to freeze.

## Challenges
My most difficult challenge when implementing this project were:
* Learning PetaLinux. While fundamentally a wrapper around Yocto, learning the commands and workflows specific to it were tricky, especially in regards to packaging the image.
* Working with the SoC. The chip itself added a significant amount of complexity. Even tracking down the physical connection between the PMOD interface and the BGA pin was non-trivial.
* Getting the clocks for the PL configured properly. The only clock available was a clock that Linux had control over, and it would shut it down since it didn't recognize anything in the device tree using it. Integrating a custom driver to keep the clock alive became a substantial challenge, so I ended up using a dummy GPIO interface that Linux would think needed the clock, thus leaving it active.

## Lessons Learned
The most important topics I learned from this project were:
* One of my big surprises was how disconnected the programmable logic development and the image/Linux development is. Xilinx has obviously tried to separate as much of the process as possible, only sharing what absolutely must be maintained between the two.
* PetaLinux isn't that great. I considered using Yocto only, which is recommended for production solutions, but the documentation is even less substantial, which is why I used PetaLinux. However, it was slow, and generally annoying to work with.
* Above all else, working with Linux is truly a never-ending pit of things to learn, especially when you start mixing in hardware.
