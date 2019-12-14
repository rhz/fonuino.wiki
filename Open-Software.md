We are planning to use the [seL4](https://sel4.systems/) microkernel as a base.
On top, we might port some parts of [Robigalia](https://robigalia.org/) to the RISC-V (or ARM or Power) platform as need arises.
Or we might use [Idris](https://www.idris-lang.org/) to code on top of seL4.
Both options sound fun :)

In the case we use [Rust](https://www.rust-lang.org/) the [riscv-rust-quickstart repo](https://github.com/riscv-rust/riscv-rust-quickstart) might be useful.

There is a [guide](https://docs.sel4.systems/Hardware/RISCV) to set up the 64-bit RISC-V tools and run the seL4 test suite for the Spike platform (the standard RISC-V simulator provided by UC Berkeley), via [QEMU](https://www.qemu.org/).

### Relevant links
* ["Developers shouldn't distribute their own software" at Drew DeVault's blog](https://drewdevault.com/2019/12/09/Developers-shouldnt-distribute.html) highlighting the importance of having a social network for software distribution. How can we make this social process more distributed (i.e. less centralised)?