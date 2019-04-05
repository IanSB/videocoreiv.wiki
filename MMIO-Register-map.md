<table>
  <tr><th>Base</th><th>Name</th><th>4CC</th><th>Found in</th><th>Comments</th></tr>
    <tr><td>7E000000</td><td>Multicore Sync Block</td><td>MULT</td><td>platform.h</td><td>Abused as "Fake framebuffer device."</td></tr>
    <tr><td>7E001000</td><td>Compact Camera Port 2 TX</td><td>ccpt</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E002000</td><td>[[VC Interrupt Controller]]</td><td>INTE</td><td>loader.bin</td><td></td></tr>
    <tr><td>7E003000</td><td>Timers</td><td>time</td><td>Documentation</td><td></td></tr>
    <tr><td>7E004000</td><td></td><td>" txp"</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E005000</td><td></td><td>jpeg</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E006000</td><td>Message -based Parallel Host Interface</td><td>mphi</td><td>platform.h</td><td></td></tr>
    <tr><td>7E007000</td><td>DMA0-14</td><td>DMA[0-14]</td><td>Documentation</td><td></td></tr>
    <tr><td>7E009000</td><td></td><td>ARBA</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E00A000</td><td></td><td>brdg</td><td>Dump unregistered MMIO.</td><td>Usage is [https://github.com/anholt/linux/blob/e50da9745215df2260169ff0685423dbf43ee2d3/drivers/soc/bcm/bcm2835-pm.c](https://github.com/anholt/linux/blob/e50da9745215df2260169ff0685423dbf43ee2d3/drivers/soc/bcm/bcm2835-pm.c)</td></tr>
    <tr><td>7E00B000</td><td>ARM Control Block</td><td></td><td>platform.h</td><td></td></tr>
    <tr><td>7E100000</td><td>Power Management</td><td>"\0\0pm"</td><td></td><td>Reset Controller and Watchdog registers. Usage is [https://github.com/anholt/linux/blob/e50da9745215df2260169ff0685423dbf43ee2d3/drivers/soc/bcm/bcm2835-pm.c](https://github.com/anholt/linux/blob/e50da9745215df2260169ff0685423dbf43ee2d3/drivers/soc/bcm/bcm2835-pm.c)</td></tr>
    <tr><td>7E101000</td><td>Clock Management</td><td>"\0\0cm"</td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7E102000</td><td></td><td>a2w</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E103000</td><td>Audio Video Standard</td><td>avs</td><td>Dump unregistered MMIO.</td><td>http://en.wikipedia.org/wiki/Audio_Video_Standard</td></tr>
    <tr><td>7E104000</td><td>Random Number Generator</td><td>rng</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E200000</td><td>GPIOs</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E201000</td><td>UART0</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E202000</td><td><a href="#wiki-altmmc">Legacy MMC host controller.</a></td><td></td><td>bootcode.bin</td><td>Used during boot by the bootrom and bootcode.bin</td></tr>
    <tr><td>7E203000</td><td>PCM</td><td>" pcm"</td><td>Documentation</td><td></td></tr>
    <tr><td>7E204000</td><td>SPI0</td><td>spim</td><td>Documentation</td><td></td></tr>
    <tr><td>7E205000</td><td>BSC0</td><td>" i2c"</td><td>Documentation</td><td>AKA I2C</td></tr>
    <tr><td>7E206000<br/>7E207000</td><td></td><td>pixv</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E208000</td><td></td><td>dpi</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E209000</td><td>Display Serial Interface</td><td>dsi</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E20C000</td><td>Pulse Width Modulator</td><td>pwm0</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E20D000</td><td></td><td>perm</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E20E000</td><td></td><td>tec</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E20F000</td><td><a href="#wiki-dragon">One Time Programmable memory (codename: Dragon)</a></td><td>otp0</td><td></td><td>Not accessible via the ARM core.</td></tr>
    <tr><td>7E210000</td><td>SLIMbus</td><td>slim</td><td>Dump unregistered MMIO.</td><td>http://en.wikipedia.org/wiki/SLIMbus</td></tr>
    <tr><td>7E211000</td><td></td><td>cpg</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E212000</td><td></td><td></td><td>Dump unregistered MMIO.</td><td>Needs confirmation, all I got was 0x448</td></tr>
    <tr><td>7E213000</td><td></td><td>AVSP</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E214000</td><td></td><td>0</td><td>bootrom</td><td></td></tr>
    <tr><td>7E215000</td><td>Auxiliaries</td><td>aux0</td><td>Documentation</td><td>UART1, SPI1 and SPI2</td></tr>
    <tr><td>7E300000</td><td>EMMC</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E400000</td><td>ddrv</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E600000</td><td>SMI</td><td>smi_</td><td>bootrom</td><td>Secondary Memory Interface</td></tr>
    <tr><td>7E800000</td><td></td><td>ucam</td><td>mailbox</td><td>Size 0x2000</td></tr>
    <tr><td>7E802000</td><td></td><td>cmi</td><td>mailbox</td><td></td></tr>
    <tr><td>7E804000</td><td>BSC1</td><td>i2c</td><td>Documentation</td><td></td></tr>
    <tr><td>7E805000</td><td>BSC2</td><td>i2c</td><td>Documentation</td><td>Used for HDMI interface </td></tr>
    <tr><td>7E806000</td><td></td><td>veca</td><td>mailbox</td><td></td></tr>
    <tr><td>7E807000</td><td></td><td>pixv</td><td>mailbox</td><td></td></tr>
    <tr><td>7E808000</td><td></td><td>hdmi</td><td>mailbox</td><td></td></tr>
    <tr><td>7E809000</td><td></td><td>hdcp</td><td>mailbox</td><td></td></tr>
    <tr><td>7E80a000</td><td></td><td>arbr</td><td>mailbox</td><td></td></tr>
    <tr><td>7E900000</td><td>dbus</td><td></td><td>mailbox</td><td>Size 0x8000 (related to hdmi?)</td></tr>
    <tr><td>7E910000</td><td>ave0</td><td></td><td>mailbox</td><td>Size 0x8000</td></tr>
    <tr><td>7E980000</td><td>USB</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7EE00000</td><td>SDRAM Controller</td><td>sdco</td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE01000</td><td>L2 Cache Controller</td><td>l2cc</td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE02000</td><td>L1 Cache Controller</td><td>l1cc</td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE04000</td><td></td><td>arbr</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7EE05000</td><td>DMA15</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7EE06000</td><td>DRAM stuff?</td><td></td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE07000</td><td>DRAM stuff?</td><td>dcrc</td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE08000</td><td></td><td>AXIP</td><td>Dump unregistered MMIO.</td><td></td></tr>
</table>


## <a name="altmmc"></a>Legacy MMC Controller.

**Base:** 0x7E202000

This is an Legacy MMC Host controller used by bootrom/bootcode.bin (and possibly other parts of the bootchain.) There is a driver for it in the [Raspberry Pi Linux tree](https://github.com/raspberrypi/linux/blob/rpi-3.2.27/drivers/mmc/host/bcm2708_mci.c), but no other official documentation exists.

### Registers:
<table>
  <tr><th>Register</th><th>Name</th><th>Comments</th></tr>
    <tr><td>0x0</td><td><a href="#wiki-mmccmdreg">Command</a></td><td></td></tr>
    <tr><td>0x4</td><td>Argument</td><td>The command argument should be written here before the command is written to 0x0</td></tr>
    <tr><td>0x8</td><td>Timeout</td><td></td></tr>
    <tr><td>0xc</td><td>ClkDiv</td><td>Set to 0x19</td></tr>
    <tr><td>0x10</td><td>Response 0</td><td></td></tr>
    <tr><td>0x14</td><td>Response 1</td><td></td></tr>
    <tr><td>0x18</td><td>Response 2</td><td></td></tr>
    <tr><td>0x1c</td><td>Response 3</td><td></td></tr>
    <tr><td>0x20</td><td><a href="#wiki-mmcresp">Status</a></td><td></td></tr>
    <tr><td>0x24</td><td></td><td></td></tr>
    <tr><td>0x28</td><td></td><td>Set to 1</td></tr>
    <tr><td>0x2c</td><td></td><td></td></tr>
    <tr><td>0x30</td><td>VDD</td><td></td></tr>
    <tr><td>0x34</td><td>EDM</td><td></td></tr>
    <tr><td>0x38</td><td>Host Config</td><td>Set to 0xA</td></tr>
    <tr><td>0x3c</td><td>HBCT</td><td>Bytecount</td></tr>
    <tr><td>0x40</td><td>Data</td><td>Data from the MMC card can be read from this FIFO 4 bytes at a time.</td></tr>
    <tr><td>0x44</td><td></td><td></td></tr>
    <tr><td>0x48</td><td></td><td></td></tr>
    <tr><td>0x4c</td><td></td><td></td></tr>
    <tr><td>0x50</td><td>HBLC</td><td>Blockcount</td></tr>

</table>

#### <a name="mmccmdreg"></a>MMC Command Register

<table>
  <tr><th>Bit(s)</th><th>Field Name</th><th>Type</th><th>Comments</th></tr>
    <tr><td>31:16</td><td></td><td></td><td></td></tr>
    <tr><td>15</td><td>Enable</td><td>R/W</td><td>Set this to 1 to when executing a command, it will reset itself to 0 when the command has finished executing.</td></tr>
    <tr><td>14</td><td>Fail Flag</td><td></td><td></td></tr>
    <tr><td>13</td><td></td><td></td><td></td></tr>
    <tr><td>12</td><td></td><td></td><td></td></tr>
    <tr><td>11</td><td>Busy</td><td>?/W</td><td>Set this to zero when executing TRANSFER_STOP or one when executing READ_MULTIPLE_BLOCKS</td></tr>
    <tr><td>10</td><td>No Response</td><td></td><td></td></tr>
    <tr><td>9</td><td>Long Response</td><td></td><td></td></tr>
    <tr><td>8</td><td></td><td></td><td></td></tr>
    <tr><td>7</td><td>Write</td><td></td><td></td></tr>
    <tr><td>6</td><td>Read</td><td></td><td></td></tr>
    <tr><td>5:0</td><td>Command</td><td>?/W</td><td>The command according to the MMC spec.</td></tr>
</table>

#### <a name="mmcresp"></a>Status Register

<table>
  <tr><th>Bit(s)</th><th>Field Name</th><th>Type</th><th>Comments</th></tr>
    <tr><td>31:1</td><td>?</td><td></td><td>Bits 7:5 and 3 are sometimes returned from a function.</td></tr>
    <tr><td>0</td><td>FIFO Status</td><td>RO</td><td>Set when there is data in the FIFO (Data Register 0x40)</td></tr>
</table>

## <a name="dragon"></a>OTP0 (codename: Dragon)

**Base:** 0x7E20F000

This is an (undocumented) interface to the OTP (unofficially codenamed Dragon) used by bootcode.bin (and probably other parts of the bootchain.)
It appears to start repeating after the 128th word. 0x80 == 0x00, 0x81 = 0x01 and so forth.
This gives us an OTP storage of 128 words[32 bit] or 512 bytes.

[Here](https://gist.github.com/3972820) is code for generating a bootcode.bin for dumping the contents of your OTP over serial.

### Registers:
<table>
  <tr><th>Register</th><th>Name</th><th>Comments</th></tr>
    <tr><td>0x0</td><td>OTP_BOOTMODE_REG</td><td></td></tr>
    <tr><td>0x4</td><td>OTP_CONFIG_REG</td><td></td></tr>
    <tr><td>0x8</td><td>OTP_CTRL_LO_REG</td><td></td></tr>
    <tr><td>0xc</td><td>OTP_CTRL_HI_REG</td><td></td></tr>
    <tr><td>0x10</td><td>OTP_STATUS_REG</td><td></td></tr>
    <tr><td>0x14</td><td>OTP_BITSEL_REG</td><td></td></tr>
    <tr><td>0x18</td><td>OTP_DATA_REG</td><td></td></tr>
    <tr><td>0x1c</td><td>OTP_ADDR_REG</td><td></td></tr>
    <tr><td>0x20</td><td>OTP_WRITE_DATA_READ_REG</td><td></td></tr>
    <tr><td>0x24</td><td>OTP_INIT_STATUS_REG</td><td></td></tr>
</table>