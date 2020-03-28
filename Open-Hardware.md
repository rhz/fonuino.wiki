Here we will document the hardware choices and specifications for the Foniuno.

## Hardware design languages
* [Kami](http://plv.csail.mit.edu/kami/) (Coq framework)
* [Bluespec](https://bluespec.com/) (Haskell-like)
* [Chisel](https://www.chisel-lang.org/) (Scala DSL)

## CPU

The most important question:
**[RISC-V](https://en.wikipedia.org/wiki/RISC-V), [ARM](https://en.wikipedia.org/wiki/ARM_architecture) or [Power](https://en.wikipedia.org/wiki/Power_ISA)?**

 &nbsp; | RISC-V RV64GC | ARMv8 | Power
--------|:-------------:|:-----:|:-----:
instruction set | 32-bit or 16-bit (RVC) | 32-bit or 16-bit (Thumb-2) | 32-bit or 16-bit (VLE)
address space | 64-bit | 64-bit and 32-bit | 64-bit and 32-bit
arithmetic | 64-bit | 64-bit and 32-bit | 64-bit and 32-bit

Take into consideration [what Lup Yuen Lee had to say](https://medium.com/@ly.lee/hey-gd32-vf103-on-risc-v-i-surrender-for-now-d39d0c7b0001) about porting [Mynewt OS](https://mynewt.apache.org/) to the development board [GD32 VF103](https://www.gigadevice.com/products/microcontrollers/gd32/risc-v/) on RISC-V.

According to [this table](https://forums.puri.sm/t/comparing-specs-of-upcoming-linux-phones/), the [PinePhone](https://www.pine64.org/pinephone/) uses an [Allwinner A64](http://files.pine64.org/doc/datasheet/pine64/A64_Datasheet_V1.1.pdf) [SoC](https://en.wikipedia.org/wiki/System_on_a_chip) with a quad-core [ARM Cortex-A53](https://en.wikipedia.org/wiki/ARM_Cortex-A53) and it costs 5 USD per chip.
The [Librem 5](https://puri.sm/products/librem-5/) uses a [NXP I.MX 8M Quad](https://www.nxp.com/docs/en/data-sheet/IMX8MDQLQCEC.pdf) SoC that also contains a quad-core ARM Cortex-A53 and it costs 20 USD per chip.
How much would it cost to have a SoC with [ARM Cortex-A55](https://en.wikipedia.org/wiki/ARM_Cortex-A55) and
[ARM Cortex-A77](https://en.wikipedia.org/wiki/ARM_Cortex-A77) working in parallel using [DynamIQ](https://en.wikipedia.org/wiki/ARM_big.LITTLE#DynamIQ)?

#### RISC-V development boards

* [SiFive boards and QEMU images](https://www.sifive.com/boards)
  * [SiFive cores and Core Designer](https://www.sifive.com/core-designer). Note that the SiFive Evaluation Agreement which must be accepted to use SiFive's Core Designer platform is draconian and I declined it. It is a pity given how cool some of these cores are.
* [Sipeed](https://www.sipeed.com/) boards
  * [Sipeed MAIX GO Suit (MAIX GO + 2.8 inch LCD + ov2640 with M12 lens)](https://www.seeedstudio.com/Sipeed-MAix-GO-Suit-for-RISC-V-AI-IoT-p-2874.html) 40.90 USD:  
Sipeed MAix Go have on board JTAG&UART based on STM32F103C8, I2S Mic, Speaker, RGB LED, Mic array connector, thumbwheel, TF card Slot and lithium battery manager chip with power path management function, all pins out, with standard M12 lens DVP camera.  
On [AliExpress](https://www.aliexpress.com/item/33033625035.html?trace=wwwdetail2mobilesitedetail&spm=a2g0o.cart.0.0.70603c00CWZEzO&mp=1) 51.50–75.50 USD
  * [Sipeed Longan Nano - RISC-V GD32VF103CBT6 Development Board](https://www.seeedstudio.com/Sipeed-Longan-Nano-RISC-V-GD32VF103CBT6-Development-Board-p-4205.html) 4.90 USD

#### RISC-V cores

* [RISC-V cores, SoCs and SoC platforms](https://riscv.org/risc-v-cores/)
* [RISC-V Rocket chip generator in Chisel](https://riscv.org/wp-content/uploads/2015/01/riscv-rocket-chip-generator-workshop-jan2015.pdf)

#### Useful links
* [Instruction set architecture](https://en.wikipedia.org/wiki/Instruction_set_architecture)
* [Comparison of instruction set architectures](https://en.wikipedia.org/wiki/Comparison_of_instruction_set_architectures)
* [RISC-V website](https://riscv.org/)
* [List of ARM microarchitectures](https://en.wikipedia.org/wiki/List_of_ARM_microarchitectures)
* [OpenPOWER Foundation](https://openpowerfoundation.org/)
* [The Next Step in the OpenPOWER Foundation Journey](https://openpowerfoundation.org/the-next-step-in-the-openpower-foundation-journey/)
* [Open source Power ISA news article at TechRepublic](https://www.techrepublic.com/article/open-source-power-isa-takes-aim-at-intel-and-arm-for-accelerator-driven-computing/)
* [Formal specification of RISC-V ISA in Haskell](https://github.com/mit-plv/riscv-semantics)
* [RISC-V Factory announcement](https://bluespec.com/2019/12/20/bluespec-unveils-groundbreaking-risc-v-factory-empowering-open-source-hardware-developers-to-build-faster-and-more-efficiently/)

## Graphics

* [RISC-V-based 3D GPU](https://think-silicon.com/2019/12/02/think-silicon-demonstrates-early-preview-of-industrys-first-risc-v-isa-based-3d-gpu-at-the-risc-v-summit/)
* [Hwacha](http://hwacha.org/)

## Wireless
* [SafeG](https://safeg.net/home/)?

## Root of trust (RoT)

* [OpenTitan](https://opentitan.org/) and its [release post at Google's security blog](https://security.googleblog.com/2019/11/opentitan-open-sourcing-transparent.html)

## Modular design

[Phonebloks](https://phonebloks.com/) is an inspiration for [modular smartphones](https://en.wikipedia.org/wiki/Modular_smartphone).
Perhaps the 4G, wifi and camera could be each a replaceable module?
Having replaceable cameras would be awesome!

Check the [MIPI Alliance](https://mipi.org/about-us) and the [PuzzlePhone](http://www.puzzlephone.com/blog-read/) too.