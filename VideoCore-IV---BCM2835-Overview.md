### The BCM2835 at a glance.
This page contains a set of diagrams taken from various patents covering the BCM2835 or related families of multimedia processor devices.  It is provided here for those interested in gaining a high level understanding quickly.  Not all information may be directly relevant to the BCM2835 but reading between the lines should work a treat.

The content is reproduced from the patents under the assumption that they are a matter of public record and the patents contain no explicit statement of copyright (as is required for copyright protection in a USA filed patent).

#### The Multimedia Processor (MMP) in a typical setup:
![SoC](images/US20110264902/FIG1A.png)
(from Patent US20110264902)

#### Functional/Hardware Blocks
![SoC](images/US20110264902/FIG1B.png)
![SoC](images/US20110264902/FIG2.png)

#### Host Device & Message Passing Host Interface
  * Low Power ARM1176JZ-F Applications Processor

#### DMA Engine

#### Scalar/Vector Processor (VPU)
  * Dual Core VideoCore IV® Multimedia Co-Processor
  * Using the vector unit, it can software decode VP6, VP7, VP8, RV, Theora, WMV9 at DVD resolutions. 
![Scalar/Vector Processor](images/US20110249744/FIG3B.png)

#### GPU and 3d Pipeline
  * Low power, high performance OpenGL-ES® 1.1/2.0 VideoCore GPU. 1 Gigapixel per second fill rate.

![3d Pipeline](images/US20110148901/FIG3.png)

#### JPEG Encoder / Decoder

#### Video Encoder / Decoder
  * 1080p30 Full HD HP H.264 Video Encode/Decode
  * The GPU can hardware decode H264, MPEG1/2/4, VC1, AVS, MJPG at 1080p30. 

#### Image Sensor Pipeline (ISP)
  * Advanced Image Sensor Pipeline (ISP) for up to 20-megapixel cameras operating at up to 220 megapixels per second

#### Hardware Video Scaler