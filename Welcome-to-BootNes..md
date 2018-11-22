Welcome to the BootableNes wiki!
<br>
**What is this project about?** <br>
The aim of this project is to build a nes emulator from scratch. This nes emulator could be booted directly from the UEFI boot menu and would be platform independent.
<br>
**What is required to build this project** <br>
Tools required: <br>
1.) gcc <br>
2.) gnu-efi or edk2 (Uefi library). <br>
3.) Qemu with Uefi firmware (OVMF). <br>
<br>
**Project state** <br>
Work on this project has just begun.

**Plan**<br>
Currently work is focused on implementing the 6502 microprocessor (CPU).
Then we would work on complex things like PPU and if possible then APU.
We have just a display Framebuffer and could load the ROM file in the memory and read instructions from it.



