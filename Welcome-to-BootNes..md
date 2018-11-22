Welcome to the BootableNes wiki!

**What is this project about?**
The aim of this project is to build a nes emulator from scratch. This nes emulator could be booted directly from the UEFI boot menu and would be platform independent.

**What is required to build this project**
Tools required:
1.) gcc
2.) gnu-efi or edk2 (Uefi library).
3.) Qemu with Uefi firmware (OVMF).

**Project state**
Work on this project has just begun.

**Plan**
Currently work is focused on implementing the 6502 microprocessor (CPU).
Then we would work on complex things like PPU and if possible then APU.
We have just a display Framebuffer and could load the ROM file in the memory and read instructions from it.



