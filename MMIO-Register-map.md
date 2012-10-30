<table>
  <tr><th>Base</th><th>Name</th><th>4CC</th><th>Found in</th><th>Comments</th></tr>
    <tr><td>7E000000</td><td>MULT</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E001000</td><td>Compact Camera Port 2 TX (ccpt)</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E002000</td><td>[[VC Interrupt Controller]] (INTE)</td><td></td><td>loader.bin</td><td></td></tr>
    <tr><td>7E003000</td><td>Timers (time)</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E004000</td><td>" txp"</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E005000</td><td>jpeg</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E006000</td><td>Message Passing Host Interface (mphi)</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E007000</td><td>DMA0-14</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E009000</td><td>ARBA</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E00A000</td><td>brdg</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E00B000</td><td>Interrupt control</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E100000</td><td>Power Management</td><td></td><td></td><td></td></tr>
    <tr><td>7E101000</td><td>Clock Management</td><td></td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7E102000</td><td>a2w??</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E103000</td><td>Audio Video Standard (avs)</td><td></td><td>Dump unregistered MMIO.</td><td>http://en.wikipedia.org/wiki/Audio_Video_Standard</td></tr>
    <tr><td>7E104000</td><td>Random Number Generator (rng)</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>

    <tr><td>7E200000</td><td>GPIOs</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E201000</td><td>UART0</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E202000</td><td><a href="#wiki-altmmc">Alternate MMC</a></td><td></td><td>bootcode.bin</td><td>Alternate interface to MMC/SD cards.</td></tr>
    <tr><td>7E203000</td><td>PCM</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E204000</td><td>SPI0</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E205000</td><td>BSC0</td><td></td><td>Documentation</td><td>AKA I2C</td></tr>
    <tr><td>7E206000<br/>7E207000</td><td></td><td>pixv</td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E208000</td><td>dpi</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E209000</td><td>Display Serial Interface (dsi)</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>


    <tr><td>7E20C000</td><td>Pulse Width Modulator (pwm0)</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E20D000</td><td>perm</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E20E000</td><td>tec</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E20F000</td><td><a href="#wiki-dragon">OTP0 (codename: Dragon)</a></td><td></td><td></td><td>Not accessible via the ARM core.</td></tr>
    <tr><td>7E210000</td><td>SLIMbus (slim)</td><td></td><td>Dump unregistered MMIO.</td><td>http://en.wikipedia.org/wiki/SLIMbus</td></tr>
    <tr><td>7E211000</td><td>cpg??</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E212000</td><td></td><td></td><td>Dump unregistered MMIO.</td><td>Needs confirmation, all I got was 0x448</td></tr>
    <tr><td>7E213000</td><td>AVSP??</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7E215000</td><td>Auxiliaries (aux0)</td><td></td><td>Documentation</td><td>UART1, SPI1 and SPI2</td></tr>

    <tr><td>7E300000</td><td>EMMC</td><td></td><td>Documentation</td><td></td></tr>

    <tr><td>7E600000</td><td>SMI?</td><td></td><td>???</td><td></td></tr>
    <tr><td>7E804000</td><td>BSC1</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7E805000</td><td>BSC2</td><td></td><td>Documentation</td><td>Used for HDMI interface </td></tr>
    <tr><td>7E980000</td><td>USB</td><td></td><td>Documentation</td><td></td></tr>

    <tr><td>7EE00000</td><td>DRAM Controller</td><td></td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE01000</td><td>DRAM stuff? (l2cc)</td><td></td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE02000</td><td>DRAM stuff? (l1cc)</td><td></td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE04000</td><td>arbr</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
    <tr><td>7EE05000</td><td>DMA15</td><td></td><td>Documentation</td><td></td></tr>
    <tr><td>7EE06000</td><td>DRAM stuff?</td><td></td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE07000</td><td>DRAM stuff? (dcrc)</td><td></td><td>bootcode.bin</td><td></td></tr>
    <tr><td>7EE08000</td><td>AXIP</td><td></td><td>Dump unregistered MMIO.</td><td></td></tr>
</table>


## <a name="altmmc"></a>Alternate MMC Controller.

**Base:** 0x7E202000

This is an (undocumented) alternate interface to the MMC card used by bootcode.bin (and probably other parts of the bootchain.) 

### Registers:
<table>
  <tr><th>Register</th><th>Name</th><th>Comments</th></tr>
    <tr><td>0x0</td><td><a href="#wiki-mmccmdreg">MMC Command</a></td><td></td></tr>
    <tr><td>0x4</td><td>MMC Command Argument</td><td>The command argument should be written here before the command is written to 0x0</td></tr>
    <tr><td>0x8</td><td></td><td></td></tr>
    <tr><td>0xc</td><td></td><td>Set to 0x19</td></tr>
    <tr><td>0x10</td><td></td><td></td></tr>
    <tr><td>0x14</td><td></td><td></td></tr>
    <tr><td>0x18</td><td></td><td></td></tr>
    <tr><td>0x1c</td><td></td><td></td></tr>
    <tr><td>0x20</td><td><a href="#wiki-mmcresp">Status</a></td><td></td></tr>
    <tr><td>0x24</td><td></td><td></td></tr>
    <tr><td>0x28</td><td></td><td>Set to 1</td></tr>
    <tr><td>0x2c</td><td></td><td></td></tr>
    <tr><td>0x30</td><td></td><td></td></tr>
    <tr><td>0x34</td><td></td><td></td></tr>
    <tr><td>0x38</td><td></td><td>Set to 0xA</td></tr>
    <tr><td>0x3c</td><td></td><td></td></tr>
    <tr><td>0x40</td><td>Data</td><td>Data from the MMC card can be read from this FIFO 4 bytes at a time.</td></tr>
</table>

#### <a name="mmccmdreg"></a>MMC Command Register

<table>
  <tr><th>Bit(s)</th><th>Field Name</th><th>Type</th><th>Comments</th></tr>
    <tr><td>31:16</td><td></td><td></td><td></td></tr>
    <tr><td>15</td><td>Command Executing</td><td>R/W</td><td>Set this to 1 to when executing a command, it will reset itself to 0 when the command has finished executing.</td></tr>
    <tr><td>14:12</td><td></td><td></td><td></td></tr>
    <tr><td>11</td><td>Unknown bit</td><td>?/W</td><td>Set this to zero when executing TRANSFER_STOP or one when executing READ_MULTIPLE_BLOCKS</td></tr>
    <tr><td>10:8</td><td></td><td></td><td></td></tr>
    <tr><td>7:0</td><td>Command</td><td>?/W</td><td>The command according to the MMC spec.</td></tr>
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
    <tr><td>0x0</td><td></td><td></td></tr>
    <tr><td>0x4</td><td></td><td></td></tr>
    <tr><td>0x8</td><td></td><td></td></tr>
    <tr><td>0xc</td><td></td><td></td></tr>
    <tr><td>0x10</td><td></td><td></td></tr>
    <tr><td>0x14</td><td></td><td></td></tr>
    <tr><td>0x18</td><td></td><td></td></tr>
    <tr><td>0x1c</td><td></td><td></td></tr>
    <tr><td>0x20</td><td></td><td></td></tr>
    <tr><td>0x24</td><td></td><td></td></tr>
    <tr><td>0x28</td><td></td><td></td></tr>
    <tr><td>0x2c</td><td></td><td></td></tr>
    <tr><td>0x30</td><td></td><td></td></tr>
    <tr><td>0x34</td><td></td><td></td></tr>
    <tr><td>0x38</td><td></td><td></td></tr>
    <tr><td>0x3c</td><td></td><td></td></tr>
    <tr><td>0x40</td><td></td><td></td></tr>
</table>