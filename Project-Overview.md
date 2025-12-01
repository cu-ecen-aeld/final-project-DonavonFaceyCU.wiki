# Overview
The goal of this project is to demonstrate the end-to-end workflow required to interface Linux to Programmable Logic on an SoC, and serve as a basis for a more complex implementation. The endpoint for this project is a compiled Linux image running on hardware connected to a seven-segment display that counts up at 1Hz upon booting.

The diagram below shows the entire chain of software/hardware interaction to be integrated:

![FinalProjectDiagram](https://github.com/cu-ecen-aeld/final-project-DonavonFaceyCU/blob/main/ECEN5713_FinalProject_Diagram.png)

The project sprints will be based around burning down the areas of this diagram with the highest risk of preventing having something to demo. 

Sprint 1 included getting Linux running on hardware (in general), connecting the GPIO to Programmable Logic, as well as getting set up with all the various tools. 

Sprint 2 will focus on connecting the programmable logic to Linux via internal IO connections. This utilizes the libgpiod library. It also includes support for 7-segment displays in PL.

Sprint 3 will involve writing a basic utility to write to the internal IOs as needed by the PL. This will leverage pieces of aesdsocket.

# Target Build System
As a result of the hardware platform described below, I will be using PetaLinux, a Xilinx proprietary wrapper around Yocto. While it is technically possible to run raw Yocto, this is generally more burdensome and not the focus of the the project. This may be fruitful as future work for others.
Other tools will be needed to implement portions of the project, including:
1. Vivado will be needed for PL compilation
2. Vitis will be needed for generating bootloader/power management firmware as well as the boot image. 

With the hardware platform selected, all tools have free licenses (but they do take up ~150 GB of disk space, even before attempting to build the linux image).

# Hardware Platform
The chosen hardware platform is a [Xilinx KV260 Development Kit](https://www.amd.com/en/products/system-on-modules/kria/k26/kv260-vision-starter-kit.html). This is one of two first party development kits (the other being the KR260) made by Xilinx for their [K26 SoM](https://www.amd.com/en/products/system-on-modules/kria/k26.html), which includes a Zynq Ultrascale+ SoC (Quad Core Cortex-A53 Processor, PL Fabric, etc) as well as DDR4 RAM, Oscillators, Power Sequencing, among other commonly implemented hardware. The SoM mounts to a carrier card, with various peripherals (USB, HDMI, Ethernet, etc). I will be using the PMOD interface, connected to these two breakout boards to simplify development:
1. [LED breakout board](https://digilent.com/shop/pmod-8ld-eight-high-brightness-leds/?srsltid=AfmBOopAwz98I-uyXVPhj6y_KwAvRTl-KikybocI9d_qKVBFjzmEicA0)
2. [Seven Segment Breakout Board](https://1bitsquared.com/products/pmod-7-segment-display?srsltid=AfmBOoo9EIr0gGeRbUyn3gphhUtETOYhBoO8t_TR0ez43wvleBpc10dW)

This [Xilinx wiki page](https://xilinx.github.io/kria-apps-docs/kv260/2021.1/build/html/docs/build_petalinux.html) walks through the PetaLinux build process on the KV260, which will be used as a starting point:

Other Relevant Documentation is listed below:

[Kria SOM GitHub.io documentation](https://xilinx.github.io/kria-apps-docs)

Kria KV260 Vision AI Starter Kit User Guide ([UG1089](https://docs.xilinx.com/access/sources/dita/map?url=ug1089-kv260-starter-kit&ft:locale=en-US))

Kria KV260 Vision AI Starter Kit Data Sheet ([DS986](https://docs.amd.com/go/en-US/ds986-kv260-starter-kit))

Kria K26 SOM Data Sheet ([DS987](https://docs.amd.com/go/en-US/ds987-k26-som))

Vitis Model Composer User Guide ([UG1483](https://docs.amd.com/access/sources/dita/map?isLatest=true&url=ug1483-model-composer-sys-gen-user-guide&ft:locale=en-US))

Vivado Design Suite User Guide: System-Level Design Entry ([UG895](https://docs.amd.com/access/sources/dita/map?isLatest=true&url=ug895-vivado-system-level-design-entry&ft:locale=en-US))

Embedded Design Development Using Vitis ([UG1701](https://docs.amd.com/access/sources/dita/map?isLatest=true&url=ug1701-vitis-accelerated-embedded&ft:locale=en-US))

Vitis Reference Guide ([UG1702](https://docs.amd.com/access/sources/dita/map?isLatest=true&url=ug1702-vitis-accelerated-reference&ft:locale=en-US))

I plan to source the main board and breakout boards myself. 

# Open Source Projects Used
I do not intend to use any open-source projects.

EDIT SPRINT2: I plan to use libgpiod as the kernel module interacting with the hardware device: https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/

# Previously Discussed Content
I intend to use pieces of aesdsocket to build a daemon that updates the LED count.

# New Content
The primary new content covered is the device tree implementation, using an overlay and xmutil utility to load programmable logic at runtime. This also includes the interface between the core running Linux and the programmable logic. Bootloaders will also likely be relevant.

# Shared Material
No material generated for this project is taken from other coursework or previous projects.
As a note, the Verilog code created will be novel. While it may be similar to content in ECEN5863, the interface needed is different from other seven segment decoders created in that class, and as such, will be pretty much completely new.

# Source Code Organization
The PetaLinux Repository will be hosted within [this repository.](https://github.com/cu-ecen-aeld/final-project-DonavonFaceyCU)

Clock Daemon and Char Driver code will be hosted [here.](https://github.com/cu-ecen-aeld/final-project-DonavonFaceyCU/tree/main/PetaLinux/uptimeclock/project-spec/meta-user/recipes-apps/uptimeclock)

EDIT SPRINT2: Custom GPIO char device is being replaced by existing libgpiod.

# Group Overview
All work is completed by Donavon Facey. Some source code is generated using ChatGPT.

# Schedule Page
The project schedule can be found here: [Project Schedule](https://github.com/users/DonavonFaceyCU/projects/1/views/1?query=sort%3Aupdated-desc+is%3Aopen&groupedBy%5BcolumnId%5D=233659450)