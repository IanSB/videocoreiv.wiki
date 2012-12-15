(Note: whether this should be named *VideoCore* graphics pipeline isn't obvious, but for the sake of simplicity we use this name).

### Shader processor with tightly coupled peripherals.

Functional blocks/stages of the Shader processor are:
* **CP** - Control Processor.
* **VCM** - Vertex Cache Manager.
* **VCD** - Vertex Cache DMA.
* **PTB** - Primitive Tile Binner.
* **PSE** - Primitive Setup Engine.
* **FEP** - Front-End Pipe.
* **CAP** - Coverage Accumulate Pipe.
* **TLB** - Tile Buffer.
* **QVI** - Interpolator.
* **QUC** - Uniforms Cache.
* **QIC** - Instruction Cache.
* **TL2** - Texture Unit L2 Cache.
* **TMU** - Texture and Memory Lookup Unit.
* **QSH** - QPU Scheduler.
* **VPM** - Vertex and Primitive Memory.
* **QPU** - Quad Processor Unit (floating point shader processors).

Possible Configuration:
* 32x32 pixel tiles.
* 3 slices of:
  * QVI, Coeffs Memory, QUC, QIC, TMU
  * 4x QPU
* Fed by a shared common pipeline of CP, VCM, VCD, PTB, FEP, CAP, TLB, QSH and VPM.


