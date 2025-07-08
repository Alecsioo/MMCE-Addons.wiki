Available since: v1.1.0

The Multiblock Disassembler is the counterpart to the assembler, designed to deconstruct multiblocks and return their components by pulling them into external systems. Like the assembler, it can interface with multiple sources depending on the active mods. Specifically, the disassembler supports the following destinations:
* EMC network

* ME system

* Player inventory

Note: To interact with an ME system, the disassembler must be linked to it via a security terminal.

## Modes of Operation
The tool supports four modes:

* Player inventory only

* Player inventory + EMC

* Player inventory + ME

* Player inventory + ME + EMC

You can cycle through these modes by either pressing the dedicated keybind (which can be found and changed under controls) or by pressing shift and scrolling with the mouse with the disassembler in hand.

It will only show functionality relevant to the currently loaded mods. For instance, if ProjectE is not installed, EMC-related features will be unavailable, but the other modes will still function.

## How to Use
To use the disassembler, shift-right-click it on the machine controller.

When returning items from a multiblock, the tool attempts to insert them in the following order:
* EMC network (if available)

* ME system (if linked)

* Player inventory

The disassembler will skip any item or fluid inventories.
The amount of blocks processed per operation can be configured in the mod options.