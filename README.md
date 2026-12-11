# casecell

CaseCell is a compact bytecode language designed for memory-constrained systems and direct hardware control. The instruction set is minimal, deterministic, and optimized for low-level operations.

### Instruction Table

| Opcode (Binary) | Symbol | Module Name | Subcode (Bytes) | Hardware-Level Action |
| :--- | :--- | :--- | :--- | :--- |
| `01001110` | **N** (block 1) | System Interrupt & Shift | `11010000 00001001 00000000 11001101 00000001` | Performs a bitwise shift and triggers a hardware interrupt `INT 01h`. |
| `01000001` | **A** | Port Output | `00100110 11100110 00000001 00000010` | Sends a data byte (`0x02`) directly to the I/O port `0x01` (`OUT` instruction). |
| `01000010` | **B** | Video Memory Init | `10111000 00000000 10111000 11001101 00000001` | Loads the segment address of the text video memory (`0xB800`) into the `AX` register. |
| `01000011` | **C** | Character Output | `10111111 00000101 00000110 00100110 11000111 00000110 00000001 00000010` | Sets the coordinate offset in `DI` and writes a pair of bytes (character + color) to video memory. |
| `01000111` | **G** | Extended Mask Operation | `00000000 00000001 00000010 01100110 00001111` | Operates with a 32-bit prefix (`0x66`) and a bitmask `0x0F`. |
| `01000110` | **F** | 32-bit Transfer / Shift | `01100110 00000001 00000010 01100110 00001111` | Performs an arithmetic `ADD` operation in 32-bit mode using mask `0x0F`. |
| `01001001` | **I** | 4-Letter Buffer — Slot 1 | `00000111 01100110 00000001` | Writes/processes the 1st byte of a four-letter word (constant `7`). |
| `01001100` | **L** | 4-Letter Buffer — Slot 2 | `00000010 01100110 00000001` | Writes/processes the 2nd byte or shifts the pointer by 1 character (`+2`). |
| `01001101` | **M** | 4-Letter Buffer — Slot 3 | `00000001 01100110 00000001` | Writes/processes the 3rd byte or increments the flag (`+1`). |
| `01001110` | **N** (block 2) | 4-Letter Buffer — Slot 4 | `00001111 01100110 00000001` | Writes/processes the 4th (final) byte with mask `15` (`0x0F`). |
| `01001110` | **N** (block 3) | Direct Port Control | `11100110 01100110 00001111 00001111 00000001 11100110 01100110 01010000 00000001 00000000 00000010` | Series of direct writes (`OUT`) to ports `0x66` and `0x50` for hardware controller management. |
| `01101110` | **n** (lowercase) | Final Launch (Jump) | `11101010 00000000 01111100 00000001 00000010` | Unconditional far jump (`JMP FAR`) to the target execution address of the main program. |

---

### Notes on the Instruction Set

*   **Deterministic Execution:** Each instruction maps directly to a hardware-level action without abstraction layers.
*   **Minimal Footprint:** The entire instruction set fits within a few bytes, making it suitable for embedded systems with strict memory constraints.
*   **Direct Hardware Control:** Ports and video memory are accessed directly, ensuring precise control over I/O operations.
*   **No Dependencies:** The interpreter requires no external libraries or runtime environments.

[code](https://github.com/bro732965-oss/casecell/blob/main/library.bin)
[sponsored](https://boosty.to/ariona.sponsored/ref)