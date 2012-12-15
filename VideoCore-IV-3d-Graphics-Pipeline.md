(Note: whether this should be named *VideoCore* graphics pipeline isn't obvious, but for the sake of simplicity we use this name).

This page contains some initial understanding of the RaspberryPi's 2835 graphics pipeline.

### Recommended Background Knowledge
* [Basic graphics](http://people.csail.mit.edu/fredo/Depiction/1_Introduction/reviewGraphics.pdf) understanding (pixels, colours, rasterisation/rendering).
* Understanding of PowerVR's [Tile Based Deferred Rendering](http://www.imgtec.com/powervr/insider/powervr_presentations/GDC%20HardwareAndOptimisation.pdf) ( **TBDR** ), [Intel's Zone Rendering](http://www.intel.com/design/chipsets/applnots/30262503.pdf) ( **ZBR** ) [US6762765](http://www.google.com/patents/US6762765), Gigapixel's work.
* Familiarity with [OpenGL ES 2.x Pixel and Vertex shaders](http://www.khronos.org/registry/gles/specs/2.0/GLSL_ES_Specification_1.0.17.pdf).
* Fabien Giesen's [A trip through the Graphics Pipeline 2011](http://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/).

### 3d Pipeline Elements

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
* **TMU** - Texture and Memory Lookup Unit (with small L1 cache).
* **QSH** - QPU Scheduler.
* **VPM** - Vertex and Primitive Memory.
* **QPU** - Quad Processor Unit (floating point shader processors).

Possible Configuration for 24 gigaflops:
* 32x32 pixel tiles.
* 3 slices of:
  * QVI, Coeffs Memory, QUC, QIC, TMU
  * 4x QPU
* Fed by a shared common pipeline of CP, VCM, VCD, PTB, FEP, CAP, TLB, QSH and VPM.

### 3d Pipeline Operation Operation
#### Glossary
**First phase Binning**

A **Coordinate Shader** is a shader derived automatically from a Vertex Shader.  The coordinate shader generates sufficient information to perform the binning operation, without wasting computational effort of applying the full vertex shader in the instance the primitive is eliminated.  For example, a coordinate shader avoids applying lighting and texturing calculations.


### QPU Instruction Set
* Fixed length instruction word of 64 bits.
* Instructions contain multiple issue slots.
* There is a slot for the **Add vector ALU** and **Multiply vector ALU**.
* Registers written in one cycle, should not be read back for 1 instruction cycle.
* Branch instructions have 3 delay slots.
* Thread switching is handled by (cooperative) thread switch instructions.
* Program may be terminated by instruction with program end signal, two delay slots will be executed before the unit becomes idle.