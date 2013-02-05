# VC Interrupt Controller

Base: 7E002000

<table>
  <tr><th>Base</th><th>Name</th><th>Found in</th><th>Comments</th></tr>
    <tr><td>7E002000</td><td></td><td></td><td></td></tr>
    <tr><td>7E002004</td><td></td><td></td><td></td></tr>
    <tr><td>7E002008</td><td></td><td></td><td></td></tr>
    <tr><td>7E00200C</td><td></td><td></td><td></td></tr>
    <tr><td>7E002010</td><td> Priority </td><td>start_cd.elf</td><td>4 bits of priority per interrupt.</td></tr>
    <tr><td>7E002014</td><td> Priority </td><td>start_cd.elf</td><td>4 bits of priority per interrupt.</td></tr>
    <tr><td>7E002018</td><td> Priority </td><td>start_cd.elf</td><td>4 bits of priority per interrupt.</td></tr>
    <tr><td>7E00201C</td><td> Priority </td><td>start_cd.elf</td><td>4 bits of priority per interrupt.</td></tr>
    <tr><td>7E002020</td><td></td><td></td><td></td></tr>
    <tr><td>7E002024</td><td></td><td></td><td></td></tr>
    <tr><td>7E002028</td><td></td><td></td><td></td></tr>
    <tr><td>7E00202C</td><td></td><td></td><td></td></tr>
    <tr><td>7E002030</td><td>Interrupt table address</td><td>loader.bin</td><td>Write the address of the interrupt vector table here to enable interrupts. You should make sure r28 contains a valid stack pointer for interrupt handlers to use before setting this. </td></tr>
    <tr><td>7E002034</td><td></td><td></td><td></td></tr>
    <tr><td>7E002038</td><td></td><td></td><td></td></tr>
    <tr><td>7E002040</td><td></td><td>start_cd</td><td>1 unknown bit of information per interrupt (0-31)</td></tr>
    <tr><td>7E002044</td><td></td><td>start_cd</td><td>1 unknown bit of information per interrupt (32-63)</td></tr>
</table>