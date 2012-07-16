At this stage we access the VideoCore IV processor in your Raspberry Pi by replacing bootcode.bin on the SD card.  This seems to be the earliest stage of intercepting execution.  At this stage the ARM processor is held in reset and the VideoCore IV is master of the show.  Your system clock will be a pedestrian 19MHz or so and the processor is not yet ready to talk to SDRAM.

# Running Your First Program

Let's make your Raspberry Pi status led flash using pure VideoCore IV code.

Prepare a SD card for bare metal VideoCore IV programming by the following:

1. Take a your working SD card and rename bootcode.bin to say old-bootcode.bin, or alternatively format a new SD card.
2. Download the flashing led binary from https://github.com/hermanhermitage/videocoreiv/blob/master/blinker01/blinker01.bin?raw=true.
3. Rename this file bootcode.bin and copy it onto your SD card.
4. Insert the SD card in your Raspberry Pi and turn on the power.
5. If all goes well the program will be loaded and your status lead will flash in a steady on-off pattern.

# Setting Up Serial Terminal

Because we are running very small programs and exploring the device the only IO capability we have is GPIO and Serial via the Mini UART on the GPIO header.
