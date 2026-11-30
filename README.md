# JS8051 – 8051 Assembler & Simulator in the Browser
 
A lightweight **8051 microcontroller simulator** written in plain JavaScript. Write 8051 assembly, assemble it, and watch it execute on a virtual board with LEDs, a 7-segment display, switches and a serial terminal – all in a single HTML file, with no installation, build step or dependencies.
 
## 🔗 Live Demo
 
**https://gunjanak.github.io/8051_Simulator_JS/**
 
Open the link in any modern browser (desktop or mobile) and start coding.
 
---
 
## Features
 
### Assembler
- Built-in **two-pass assembler** for 8051 assembly – write code directly in the editor.
- Supports the standard 8051 instruction set, including data transfer, arithmetic, logic, bit operations, jumps/calls, `MOVC`, `MOVX`, `MUL`, `DIV`, `DA A`, `DJNZ`, `CJNE`, `JBC`, `RETI` and more.
- Directives: `ORG`, `EQU`, `DB`, `DW`, `END`.
- Labels, `$` (current address), expressions, and decimal, hex (`0FFh`), and character (`'A'`) literals.
- Predefined names for SFRs and bits (`P0`, `P1`, `TMOD`, `TCON`, `IE`, `SBUF`, `ACC`, `PSW`, `CY`, `TR0`, `TF0`, …).
- `AJMP`, `ACALL` and `CALL` are accepted and assembled as their long forms.
- Clear error messages with **line numbers** (e.g. out-of-range relative jumps, unknown instructions).
- Shows the total assembled size in bytes.
### Assembly Listing
- Side-by-side listing of **address, machine code bytes and source line**.
- The **current instruction is highlighted** and scrolled into view as the program runs or steps.
### Execution Control
- **Assemble** – assemble the source and load it into code memory.
- **Run / Pause** – run continuously.
- **Step** – execute one instruction at a time.
- **Reset** – reset the CPU and peripherals.
- **Speed selector** – Slow, Medium, Fast and Max.
- **Floating toolbar** – the control bar stays pinned to the top of the window while you scroll, so you can Step or Run while looking at the listing, registers or memory further down the page. A status message next to the buttons shows the assemble result or errors.
### CPU & Register View
- Live display of **A, B, R0–R7 (of the active register bank), DPTR, SP, PC, PSW**.
- Live display of **TMOD, TCON, TH0/TL0, TH1/TL1, IE** and ports **P0–P3**.
- Flag display (**CY, AC, OV, P**) plus a **cycle counter** with elapsed time at a 12 MHz clock.
### Memory
- **Internal RAM viewer** (00–7F) updating in real time.
- **Memory editor** – write your own data into memory:
  - Choose **Internal RAM (00–7F)** or **External RAM / XDATA (0000–FFFF)**.
  - Enter a hex start address and one or more hex bytes (separated by spaces or commas; `0x55` and `7Fh` forms are accepted).
  - Input validation for bad addresses, bad bytes and data running past the end of memory.
  - **External RAM window** showing 128 bytes, with a "View XDATA here" button to jump to any address – ideal for checking `MOVX` results.
  - **"Keep after Reset / Assemble"** option – data you enter is re-applied after every reset, so lookup tables and test inputs survive re-assembly. A **Clear preloads** button removes them.
### Virtual Board
- **8 LEDs on P1** (1 = on).
- **7-segment display on P0** (bits 0–6 = segments a–g, bit 7 = decimal point).
- **8 toggle switches on P2** – click to change the input value read by your program.
- **Serial terminal** – bytes written to `SBUF` appear as text output.
### Peripherals
- **Timer 0 and Timer 1** in modes 0, 1 and 2 (13-bit, 16-bit and 8-bit auto-reload).
- **Timer interrupts** with vector addresses `000Bh` (Timer 0) and `001Bh` (Timer 1), controlled by `IE`.
- Register banks via `RS0/RS1`, bit-addressable RAM (20h–2Fh) and SFR bit addressing.
### Built-in Example Programs
Pick one from the dropdown to load it instantly:
 
| Example | Demonstrates |
|---|---|
| **LED chaser (P1)** | Rotating a single lit LED with a delay loop |
| **Switches to LEDs** | Reading P2 switches and mirroring them to P1 |
| **7-segment counter 0–9** | Table lookup with `MOVC` driving the display on P0 |
| **Timer 0 interrupt** | Timer 0 (mode 2) interrupt toggling an LED |
| **Serial hello** | Sending a text string through the serial port |
 
### Other
- Runs **entirely in your browser** – no server, no data leaves your device.
- **Single self-contained file** (`index.html`), easy to host or fork.
- **Responsive layout** for desktop and mobile, with automatic **light/dark theme**.
---
 
## Quick Start
 
1. Open the [live demo](https://gunjanak.github.io/8051_Simulator_JS/).
2. Pick an example from the dropdown, or type your own assembly.
3. Click **Assemble**.
4. Click **Run** to execute, or **Step** to go one instruction at a time.
5. Toggle the P2 switches, watch the LEDs, 7-segment display, registers and memory update.
### Example program
 
```asm
; One LED travels along P1 (1 = LED on)
        ORG 0
        MOV A,#01h
loop:   MOV P1,A
        RL A
        LCALL delay
        SJMP loop
delay:  MOV R2,#0FFh
d1:     MOV R3,#0FFh
d2:     DJNZ R3,d2
        DJNZ R2,d1
        RET
```
 
### Using the memory editor
 
To preload a table at internal RAM address `30h`:
 
1. Set **Memory** to *Internal RAM*, **Address** to `30`, and **Data** to `3F 06 5B 4F`.
2. Click **Write** (or press Enter).
3. Your program can now read it with `MOV A,30h` or indirect addressing `MOV A,@R0`.
---
 
## Run Locally
 
No build needed. Clone the repository and open the file:
 
```bash
git clone https://github.com/gunjanak/8051_Simulator_JS.git
cd 8051_Simulator_JS
# open index.html in your browser
```
 
## Deploy Your Own Copy
 
The project is a static page, so any static host works. With **GitHub Pages**: *Settings → Pages → Deploy from a branch → `main` / root*.
 
## Known Limitations
 
- Serial output only – serial **receive** is not simulated.
- Timer modes 0–2 are supported; **mode 3** is not.
- Only the timer interrupts are modelled (no external interrupts `INT0/INT1`, serial interrupt or priority levels).
- Timing is cycle-based at a fixed 12 MHz clock.
## Contributing
 
Issues and pull requests are welcome – ideas include serial receive, external interrupts, timer mode 3, breakpoints and an LCD/keypad peripheral.
 
## License
 
Add a license of your choice (for example MIT) in a `LICENSE` file.
 
