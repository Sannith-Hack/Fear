# Microprocessors and Interfacing (MPI) - Ultimate Exam Preparation Guide

*This document contains exhaustive, detailed answers to EVERY single question from the previous year paper (including all 'OR' choices), complete with Mermaid diagrams, real-life analogies, and in-depth explanations.*

---

## 1. Syllabus Analysis & Important Expected Questions
Based on the syllabus for OE3213EC, these are the high-priority expected questions for your exam tomorrow:

### UNIT-I & UNIT-II: 8085 & 8086 Architecture
1. **[12 Marks]** Functional block diagram & architecture of the **8086 Microprocessor**.
2. **[12 Marks]** **Memory Segmentation** in 8086. What are its advantages?
3. **[12 Marks]** **Register Organization** of the 8086 microprocessor.
4. **[12 Marks]** Pin diagram of the 8086 microprocessor in **Minimum Mode** and **Maximum Mode**.
5. **[7/10 Marks]** Addressing modes of the **8085 & 8086 microprocessors**.

### UNIT-III: Instructions & Programming
6. **[10 Marks]** **Assembler Directives** (ASSUME, DB, DW, EQU, ORG, END) and **Macros**.
7. **[12 Marks]** 8086 ALPs for: Sorting ascending/descending, Block data transfer, Largest/Smallest number in an array.

### UNIT-IV & UNIT-V: Peripherals & Interrupts
8. **[12 Marks]** Block diagram of the **8255 Programmable Peripheral Interface (PPI)** and modes of operation.
9. **[12 Marks]** Stepper Motor Interfacing and ADC/DAC interfacing.
10. **[12 Marks]** Block diagram and operation of the **8259 PIC** and **8257 DMA Controller**.
11. **[10 Marks]** The **Interrupt Vector Table (IVT)** in 8086.

---

## 2. Solutions to Previous Year Questions (Semester Paper 5017_4)

### SECTION A (Short Answer Questions - 1 Mark Each)

**1(a) How the clock signals are generated in 8085 microprocessor?**
The 8085 has an internal on-chip clock generator. It requires an external crystal oscillator (or LC/RC network) connected to pins **X1** and **X2**. The internal clock frequency generated is exactly half of the external crystal frequency. For example, a 6 MHz external crystal produces a 3 MHz internal operating frequency. The generated clock is also outputted on the `CLK OUT` pin to synchronize external peripherals.
> **Real-Life Example:** Think of the crystal oscillator as the drummer in a marching band. The microprocessor steps perfectly to every second beat of the drum.

**1(b) What are the hardware interrupts of 8085 microprocessor?**
The 8085 features five hardware interrupts, prioritized as follows:
1. TRAP (Highest Priority, Non-maskable, Edge & Level Triggered)
2. RST 7.5 (Maskable, Edge Triggered)
3. RST 6.5 (Maskable, Level Triggered)
4. RST 5.5 (Maskable, Level Triggered)
5. INTR (Lowest Priority, Maskable, Level Triggered)

**1(c) Define minimum mode and maximum mode operations in 8086 microprocessor.**
- **Minimum Mode (`MN/MX'` pin tied to VCC):** The 8086 operates as a single, standalone processor. It generates all memory and I/O control signals (like ALE, RD, WR) internally.
- **Maximum Mode (`MN/MX'` pin tied to GND):** The 8086 operates in a multiprocessor environment. It offloads control signal generation to an external **8288 Bus Controller**.
> **Real-Life Example:** Minimum mode is a solo chef who cooks and serves. Maximum mode is an executive chef (8086) who relies on a waiter (8288) to handle customer interactions.

**1(d) Explain about HOLD and HLDA signals of 8086 microprocessor.**
- **HOLD:** An active-high input signal from another bus master (like a DMA controller) requesting control of the system address, data, and control buses.
- **HLDA (Hold Acknowledge):** An active-high output signal from the 8086. It indicates that the 8086 has received the HOLD request and has placed its buses into a high-impedance (floating) state, allowing the requester to take over.

**1(e) Draw the register to register instruction format.**
In 8086, a register-to-register instruction (e.g., `MOV AX, BX`) requires 2 bytes:
- **Byte 1 (Opcode):** `[Opcode (6 bits)] [D (Direction bit)] [W (Word/Byte bit)]`
- **Byte 2 (MOD-REG-R/M):** `[MOD (2 bits)] [REG (3 bits)] [R/M (3 bits)]`
For register-to-register, MOD is `11`.

**1(f/j) Define Macros.**
A Macro is a sequence of assembly language instructions assigned a single identifier name. During assembly, the assembler replaces every macro call with the full block of code it represents. This saves typing but increases the final compiled file size.
> **Real-Life Example:** Using a "Text Expander" shortcut on your phone. Typing "brb" expands to "be right back" everywhere you type it.

**1(g) Draw the CWR format for BSR mode of 8255 PPI.**
The Bit Set/Reset (BSR) mode modifies individual bits of Port C. The Control Word Register (CWR) format is:
`[D7=0] [D6=X] [D5=X] [D4=X] [D3=Bit_Select_2] [D2=Bit_Select_1] [D1=Bit_Select_0] [D0=Set/Reset]`
- D7 = 0 indicates BSR mode.
- D0 = 1 (Set), D0 = 0 (Reset).

**1(h) Define I/O mode operation of 8255 PPI.**
I/O Mode is activated when D7 of the CWR is `1`. It configures the ports for parallel data transfer in three modes:
- **Mode 0:** Simple basic I/O without handshaking.
- **Mode 1:** Strobed I/O using Port C bits for handshaking.
- **Mode 2:** Bidirectional bus data transfer (Port A only).

**1(i) What is serial communication?**
Serial communication is a data transmission method where bits are sent sequentially, one at a time, over a single communication channel or wire. It is highly cost-effective for long-distance communication compared to parallel transmission.
> **Real-Life Example:** A single-lane drive-through where cars (bits) go one by one, rather than an 8-lane toll plaza where 8 cars go at once.

**1(f/i) Define interrupt.**
An interrupt is an external or internal event that forces the microprocessor to temporarily suspend its current program, execute a specialized background task called the Interrupt Service Routine (ISR), and then return to the main program exactly where it left off.
> **Real-Life Example:** You are reading a book (Main Program). The doorbell rings (Interrupt). You put a bookmark in (Save state to Stack), go answer the door (Execute ISR), and then return to reading.

---

### SECTION B (Long Answer Questions - 12 Marks)

#### 2(a) Draw and explain the architecture of 8085 microprocessor.

The Intel 8085 is an 8-bit microprocessor. Its architecture can be broadly divided into several main functional blocks that work together to fetch, decode, and execute instructions.

```mermaid
graph TD
    bus["8-bit Internal Data Bus"]
    ALU["Arithmetic Logic Unit (ALU)"] --> bus
    ACC["Accumulator (A)"] --> ALU
    TMP["Temporary Register"] --> ALU
    FLAG["Flag Register"] --> ALU
    
    bus --> REGS["General Registers (B, C, D, E, H, L)"]
    bus --> PC["Program Counter (16-bit)"]
    bus --> SP["Stack Pointer (16-bit)"]
    
    ID["Instruction Decoder"] --> TC["Timing & Control Unit"]
    bus --> ID
    TC --> EXT["External Signals (RD, WR, ALE, S0, S1)"]
```

**Detailed Explanation:**
1. **Arithmetic and Logic Unit (ALU):** The core engine that performs 8-bit arithmetic (ADD, SUB) and logical operations (AND, OR, XOR). It takes one operand from the Accumulator and the other from a Temporary register, and stores the final result back into the Accumulator.
2. **Registers and Memory:**
   - **Accumulator (Register A):** The most important 8-bit register. It is implicitly used in most ALU operations.
   - **General Purpose Registers (B, C, D, E, H, L):** Six 8-bit registers used to hold temporary variables. They can be combined into 16-bit pairs (BC, DE, HL). The **HL pair** acts as a memory pointer (referred to as 'M').
   - **Program Counter (PC):** A 16-bit register that tracks the memory address of the *next* instruction to be fetched. It auto-increments.
   - **Stack Pointer (SP):** A 16-bit register pointing to the top of the Stack memory, used during `PUSH`/`POP` and Subroutine `CALL`s.
3. **Flag Register:** A 5-bit status register indicating the state of the ALU after an operation:
   - **Carry (CY):** Set if an operation results in an overflow.
   - **Parity (P):** Set if the result has an even number of 1s.
   - **Auxiliary Carry (AC):** Set if a carry goes from bit 3 to 4 (used for BCD).
   - **Zero (Z):** Set if the result is 00H.
   - **Sign (S):** Set if the MSB is 1 (negative).
4. **Timing and Control Unit:** Generates internal and external control signals (like `RD'`, `WR'`, `ALE`) to synchronize the entire system with the clock.

> **Real-Life Analogy:** Think of the 8085 as an office worker. The **Accumulator** is their primary notepad. The **ALU** is their calculator. The **General Registers** are sticky notes. The **Program Counter** is their to-do list, telling them exactly which task to perform next.

**OR**

#### 2(b) Explain the multiple interrupts and priorities of 8085 microprocessor.

An interrupt allows external devices to get the CPU's immediate attention. The 8085 has five hardware interrupts. When an interrupt occurs, the CPU finishes the current instruction, pushes the Program Counter to the stack, and jumps to a specific memory location called a Vector Address.

```mermaid
graph LR
    Dev1[Emergency Event] -->|TRAP| CPU[8085 Microprocessor]
    Dev2[High Priority Device] -->|RST 7.5| CPU
    Dev3[Medium Device] -->|RST 6.5| CPU
    Dev4[Medium Device] -->|RST 5.5| CPU
    Dev5[Slow Peripheral] -->|INTR| CPU
```

| Interrupt | Priority | Trigger Type | Maskable? | Vector Address |
| :--- | :---: | :--- | :---: | :--- |
| **TRAP** | 1 (Highest) | Edge & Level | **No** (NMI) | 0024H |
| **RST 7.5** | 2 | Edge only | Yes | 003CH |
| **RST 6.5** | 3 | Level only | Yes | 0034H |
| **RST 5.5** | 4 | Level only | Yes | 002CH |
| **INTR** | 5 (Lowest) | Level only | Yes | Not Vectored |

1. **TRAP (Non-Maskable Interrupt):** You cannot disable it using the `DI` (Disable Interrupt) instruction. It is used for catastrophic emergencies like a sudden power drop. It requires the signal to go high (edge) and stay high (level).
   > **Real-Life Analogy:** TRAP is the building's Fire Alarm. Even if you put on noise-canceling headphones to "mask" distractions, you MUST evacuate immediately.
2. **RST 7.5, 6.5, 5.5 (Vectored Interrupts):** These are maskable. You can disable them globally with `DI` or individually using the `SIM` (Set Interrupt Mask) instruction. RST 7.5 is unique because it is positive-edge triggered and latches the request internally.
   > **Real-Life Analogy:** A phone call from your boss. High priority, but if you are deeply focused, you can put your phone on "Do Not Disturb" (Masking).
3. **INTR (Non-Vectored):** When INTR is pulled high, the processor sends an `INTA'` (Interrupt Acknowledge) signal. The external device must then put a specific `RST` or `CALL` instruction onto the data bus to tell the CPU where to go.

---

#### 3(a) Draw the pin diagram of 8086 microprocessor in maximum mode and explain each pin in detail.

When the `MN/MX'` pin is grounded (0V), the 8086 enters Maximum Mode. In this mode, the 8086 operates alongside coprocessors (like the 8087 Math Coprocessor) and delegates control signal generation to an **8288 Bus Controller**.

```mermaid
graph LR
    CPU["8086 CPU (MN/MX' = GND)"]
    BUS["8288 Bus Controller"]
    CPU -- S0, S1, S2 --> BUS
    BUS -- MRDC, MWTC, IORC, IOWC --> RAM["System Memory & I/O"]
    CO["8087 Coprocessor"] -- RQ/GT0 --> CPU
    CPU -- QS0, QS1 --> CO
```

**Maximum Mode Specific Pins (Pins 24 to 31 change function):**
1. **S0', S1', S2' (Status Signals):** Instead of generating RD/WR directly, the 8086 outputs a 3-bit code to the 8288 Bus Controller indicating its current state.
   - `001`: Read I/O port
   - `010`: Write I/O port
   - `101`: Read Memory
   - `110`: Write Memory
2. **RQ'/GT0' and RQ'/GT1' (Request/Grant):** Replaces HOLD/HLDA. Because maximum mode supports multiple processors, other processors force these lines low to request the bus. The 8086 responds by pulsing the same line low to grant the bus. GT0 has higher priority.
3. **LOCK':** When the 8086 executes an instruction with the `LOCK` prefix, it pulls this pin low. This physically locks out other processors from accessing the shared system bus, ensuring safe execution of critical instructions.
4. **QS0, QS1 (Queue Status):** These pins broadcast the status of the 8086's internal 6-byte instruction queue to external coprocessors.
   - `00`: No operation
   - `01`: First byte of opcode from queue
   - `10`: Empty the queue
   - `11`: Subsequent byte from queue

> **Real-Life Analogy:** Maximum mode is like a CEO (8086). Instead of writing emails manually (RD/WR signals), the CEO just tells the secretary (8288 Bus Controller) what needs to be said via a short code (S0, S1, S2), and the secretary drafts and sends the emails.

**OR**

#### 3(b) Explain briefly the register organization of 8086 microprocessor.

The 8086 has fourteen 16-bit registers, grouped into four main categories.

```mermaid
graph TD
    Gen["General Purpose"]
    Gen --> AX["AX (AH, AL) - Accumulator"]
    Gen --> BX["BX (BH, BL) - Base"]
    Gen --> CX["CX (CH, CL) - Count"]
    Gen --> DX["DX (DH, DL) - Data"]
    
    Seg["Segment Registers"]
    Seg --> CS["CS - Code Segment"]
    Seg --> DS["DS - Data Segment"]
    Seg --> SS["SS - Stack Segment"]
    Seg --> ES["ES - Extra Segment"]
    
    Ptr["Pointers & Indexes"]
    Ptr --> SP["SP - Stack Pointer"]
    Ptr --> BP["BP - Base Pointer"]
    Ptr --> SI["SI - Source Index"]
    Ptr --> DI["DI - Destination Index"]
    
    Spec["Special Registers"]
    Spec --> IP["IP - Instruction Pointer"]
    Spec --> FLAGS["Flags Register (16-bit)"]
```

1. **General Purpose Registers (AX, BX, CX, DX):** 
   These can hold 16-bit data or be split into two 8-bit halves (e.g., AH and AL).
   - **AX (Accumulator):** The main register for arithmetic, mult/div, and I/O port operations.
   - **BX (Base):** Holds the base address of variables or arrays in memory.
   - **CX (Count):** Automatically decrements during `LOOP` and string instructions.
   - **DX (Data):** Holds I/O port addresses and stores the upper 16 bits in massive multiplication operations.
2. **Segment Registers (CS, DS, SS, ES):**
   The 8086 has a 20-bit address bus (1MB memory) but 16-bit registers. Memory is divided into 64KB segments. These registers hold the starting base addresses of those segments.
3. **Pointers and Indexes (IP, SP, BP, SI, DI):**
   These hold "Offsets" (the exact distance from the segment base address).
   - **IP (Instruction Pointer):** Paired with CS (CS:IP) to point to the next code instruction.
   - **SP (Stack Pointer):** Paired with SS (SS:SP) to point to the top of the stack.
   - **SI/DI (Source/Destination Index):** Used heavily for array and string manipulations (DS:SI and ES:DI).
4. **Flag Register:** A 16-bit register containing 9 active flags (6 Status Flags: Carry, Parity, Auxiliary, Zero, Sign, Overflow; and 3 Control Flags: Trap, Interrupt Enable, Direction).

> **Real-Life Analogy:** Think of the **Segment Register** as the chapter number of a book, and the **Pointer/Index Register** as the exact line number on the page. Together (Chapter 5, Line 12), they form the exact physical address of the data you want to read.

---

#### 4(a) Explain the string manipulation instructions of 8086 microprocessor.

Strings in 8086 are continuous blocks of bytes or words in memory. The 8086 provides powerful instructions to manipulate these strings efficiently without needing manual loops.
- **Source:** Pointed to by **DS:SI** (Data Segment : Source Index)
- **Destination:** Pointed to by **ES:DI** (Extra Segment : Destination Index)
- **Direction:** If the Direction Flag (DF) is 0, SI/DI auto-increment. If DF=1, they auto-decrement.

**Core Instructions:**
1. **MOVSB/MOVSW (Move String Byte/Word):** 
   Copies a byte or word from `[DS:SI]` to `[ES:DI]`.
   - *Example:* Combined with the `REP` (Repeat) prefix, `REP MOVSB` will instantly copy an entire block of memory of size `CX` from source to destination.
2. **CMPSB/CMPSW (Compare String Byte/Word):** 
   Compares `[DS:SI]` with `[ES:DI]` by subtracting them (updating flags only).
   - *Example:* Used with `REPE` (Repeat while Equal) to check if two passwords or strings are exactly identical. It stops the moment a mismatch is found.
3. **SCASB/SCASW (Scan String Byte/Word):** 
   Compares a specific character stored in the Accumulator (AL/AX) with the string at `[ES:DI]`.
   - *Example:* Used with `REPNE` to quickly search a giant block of text to find the location of a specific letter, like 'Z'.
4. **LODSB/STOSB (Load/Store String):** 
   `LODSB` loads a byte from the string into AL. `STOSB` stores AL into the string at ES:DI.

> **Real-Life Analogy:** `REP MOVSB` is exactly like highlighting a paragraph of text, hitting Ctrl+C, and hitting Ctrl+V. It moves massive amounts of data in a single command.

**OR**

#### 4(b) Write an assembly language program for sorting the numbers in ascending order.

This program uses the **Bubble Sort** algorithm.
> **Real-Life Analogy:** Bubble sort is like standing in a line of students ordered by height. You compare yourself to the person next to you. If you are taller, you swap places. You keep doing this until the tallest person "bubbles" to the back of the line.

```assembly
ASSUME CS:CODE, DS:DATA
DATA SEGMENT
    ARRAY DB 45H, 12H, 89H, 02H, 32H  ; Unsorted Array of 5 elements
    COUNT EQU 05H                     ; Total numbers
DATA ENDS

CODE SEGMENT
START:
    MOV AX, DATA       
    MOV DS, AX         ; Initialize Data Segment

    MOV CH, COUNT-1    ; CH = Outer Loop counter (N-1 passes)
OUTER_LOOP:
    MOV CL, CH         ; CL = Inner Loop counter (Comparisons per pass)
    LEA SI, ARRAY      ; Point SI to first element in the array

INNER_LOOP:
    MOV AL, [SI]       ; AL = Current element
    INC SI             ; Point to Next element
    CMP AL, [SI]       ; Compare Current with Next
    JC NO_SWAP         ; If Current < Next (Carry generated), do NOT swap
    JZ NO_SWAP         ; If Current == Next, do NOT swap

    ; Swap logic if Current > Next
    XCHG AL, [SI]      ; Exchange AL with Next element
    DEC SI             ; Point back to Current element
    MOV [SI], AL       ; Overwrite Current with smaller value
    INC SI             ; Point to Next element again

NO_SWAP:
    DEC CL             ; Decrement inner loop counter
    JNZ INNER_LOOP     ; Repeat inner loop until CL = 0

    DEC CH             ; Decrement outer loop counter
    JNZ OUTER_LOOP     ; Repeat outer loop until CH = 0

    MOV AH, 4CH        ; DOS Exit Service
    INT 21H
CODE ENDS
END START
```

---

#### 5(a) Draw and explain the internal architecture of 8255 PPI.

The 8255 Programmable Peripheral Interface is the bridge between the microprocessor and parallel devices (like keyboards, printers, ADCs, displays).

```mermaid
graph LR
    CPU["8086 System Bus (D0-D7)"] <--> DBUFF["Data Bus Buffer"]
    CPU_CTRL["RD, WR, A0, A1, CS, RESET"] --> RW["Read/Write Control Logic"]
    
    DBUFF <--> GA["Group A Control"]
    DBUFF <--> GB["Group B Control"]
    RW --> GA
    RW --> GB
    
    GA <--> PA["Port A (8-bit)"]
    GA <--> PCU["Port C Upper (4-bit)"]
    
    GB <--> PB["Port B (8-bit)"]
    GB <--> PCL["Port C Lower (4-bit)"]
    
    PA <--> DEV1["Printer / Keyboard"]
    PB <--> DEV2["ADC / DAC"]
```

**Internal Architecture Components:**
1. **Data Bus Buffer:** An 8-bit bidirectional buffer connecting the 8255 to the CPU's internal data bus. All control words and data pass through here.
2. **Read/Write Control Logic:** Receives control signals from the CPU. The `A0` and `A1` pins select the target port:
   - `00`: Port A
   - `01`: Port B
   - `10`: Port C
   - `11`: Control Word Register (CWR)
3. **Group A and Group B Controls:** These logical blocks receive commands from the CPU and configure the ports. Group A controls Port A and the upper half of Port C. Group B controls Port B and the lower half of Port C.
4. **Port A, Port B, Port C:** Three 8-bit ports (24 I/O pins total). Port C can be split into two 4-bit ports, often used to pass hardware "handshaking" signals (like "Data Ready" or "Acknowledge") to orchestrate data flow for Ports A and B.

> **Real-Life Analogy:** Think of the 8255 as a multi-port USB Hub on your laptop. The laptop (CPU) has one main connection, but the hub (8255) intelligently splits it so you can connect a printer (Port A), a mouse (Port B), and LED status indicators (Port C) all at once.

**OR**

#### 5(b) Explain the operation of stepper motor interfacing with 8086 microprocessor.

A stepper motor rotates in precise, fixed angular steps instead of spinning freely like a regular DC motor.

```mermaid
graph LR
    CPU["8086 CPU"] -->|Data Bus| PPI["8255 PPI (Port A)"]
    PPI -->|4-bit Data| Driver["ULN2003 Motor Driver"]
    Driver -->|High Current| Motor["Stepper Motor Coils (A, B, C, D)"]
```

**Interfacing Mechanism:**
A microprocessor cannot drive a stepper motor directly because the motor requires high current and voltage (e.g., 12V, 500mA). Therefore, a driver IC like the **ULN2003** (a Darlington transistor array) is placed between the 8255 PPI and the motor. 

**Operation & Software Logic (Full-Step Sequence):**
A common 4-phase unipolar stepper motor has four stator coils. To rotate the motor, the CPU must send specific hex values to Port A of the 8255, energizing the coils in a continuous sequence.
1. `09H` (1001 binary) - Coils A & D energized
2. `0CH` (1100 binary) - Coils A & B energized
3. `06H` (0110 binary) - Coils B & C energized
4. `03H` (0011 binary) - Coils C & D energized

**Crucial Step:** Between sending each hex code, the software MUST call a **Delay Subroutine**. The motor requires physical, mechanical time to physically move to the new position.
> **Real-Life Example:** Stepper motors are the exact motors used inside **3D Printers** and **CNC Machines**. To print a perfect circle, the CPU calculates exactly how many "steps" the motor needs to turn to move the print head 1 millimeter. Without the delay loop, the electrical pulses arrive too fast, and the motor simply vibrates in place instead of rotating.

---

#### 6(a) Draw the structure of interrupt vector table and explain in detail.

The Interrupt Vector Table (IVT) in the 8086 is a lookup table stored at the absolute bottom of RAM (`00000H` to `003FFH`). It contains the physical memory addresses (vectors) of 256 different Interrupt Service Routines (ISRs).

```mermaid
graph TD
    IVT["Memory Address 00000H to 003FFH (1 KB Total)"]
    Type0["Type 0: Divide by Zero (4 bytes)"] --> IVT
    Type1["Type 1: Single Step (4 bytes)"] --> IVT
    Type2["Type 2: NMI (4 bytes)"] --> IVT
    Type3["Type 3: Breakpoint (4 bytes)"] --> IVT
    Type4["Type 4: Overflow (4 bytes)"] --> IVT
    Reserved["Type 5-31: Reserved for Intel"] --> IVT
    User["Type 32-255: User Defined (Hardware/DOS)"] --> IVT
```

**Structure & Memory Organization:**
- The 8086 supports 256 different interrupts (Type 0 to Type 255).
- Each interrupt requires exactly **4 bytes** of memory (2 bytes to store the new Instruction Pointer `IP`, and 2 bytes to store the new Code Segment `CS`).
- Total size = 256 types × 4 bytes = 1024 bytes (1 KB).
- **Formula:** To find the physical address in the IVT for a specific interrupt Type N, the processor calculates: `Address = N * 4`.

**Predefined Interrupts (Types 0-4):**
- **Type 0 (Divide Error):** Automatically triggered if your code attempts to divide a number by zero or if the quotient is too large.
- **Type 1 (Single Step):** Used by software debuggers. If the Trap Flag is set, this interrupt triggers after every single instruction, allowing you to inspect registers line-by-line.
- **Type 2 (NMI):** Hardwired to the NMI pin for critical hardware failures.
- **Type 3 (Breakpoint):** Inserted by debuggers (like `INT 3`) to pause the program at a specific line.
- **Type 4 (Overflow):** Triggered by the `INTO` instruction if the Overflow flag is set.

> **Real-Life Analogy:** The IVT is like a building's emergency directory. If "Emergency Type 0 (Fire)" happens, the directory points you to "Room 404" (the ISR address) to find the fire extinguisher instructions.

**OR**

#### 6(b) Explain the operation of DMA controller 8257 with 8086 microprocessor.

**Direct Memory Access (DMA)** is a hardware feature allowing high-speed peripherals (like Hard Disks) to transfer huge amounts of data directly to RAM, entirely bypassing the CPU. The 8257 is a 4-channel DMA controller.

```mermaid
sequenceDiagram
    participant HD as High-Speed Device (Disk)
    participant DMA as 8257 DMA Controller
    participant CPU as 8086 CPU
    
    HD->>DMA: 1. DRQ (I have massive data ready!)
    DMA->>CPU: 2. HRQ / HOLD (CPU, pause and give me the bus)
    CPU->>DMA: 3. HLDA (I am paused. The bus is yours.)
    DMA->>HD: 4. DACK (Device, go ahead and send data)
    Note over HD, DMA: Data flows directly from Disk to RAM via System Bus!
    DMA->>CPU: 5. Drop HRQ (I'm done. You can resume.)
```

**Operation Mechanism:**
1. **Request:** When an I/O device is ready, it sends a DMA request signal (DRQ) to one of the 8257's channels.
2. **Hold Request:** The 8257 sends a Hold Request (HRQ) to the 8086's HOLD pin.
3. **Acknowledge:** The 8086 completes its current machine cycle, floats its buses (tri-state), and sends a Hold Acknowledge (HLDA) signal.
4. **DMA Bus Mastership:** The 8257 becomes the boss. It outputs the target memory address and asserts the correct control signals (MEMW, IOR).
5. **Transfer:** The data bypasses the CPU entirely, moving straight from the device to memory.
6. **End of Transfer:** After the `Terminal Count` reaches zero, the 8257 deactivates HRQ, returning control to the 8086.

> **Real-Life Example:** Imagine you (the CPU) are carrying boxes (data) from a delivery truck (Hard Disk) into the house (RAM), one box at a time. It's incredibly slow. 
> DMA is like hiring a conveyor belt company (8257). You step aside (HOLD), the conveyor belt moves thousands of boxes directly into the house instantly, and then you go back to your normal tasks.

---

#### 7(a) Explain the various types of Machine control and Flag manipulation instructions.

These special instructions in the 8086 do not perform math or move data. Instead, they control processor states or manipulate specific flags in the Flag Register.

**1. Flag Manipulation Instructions:**
These instructions directly alter the state of specific control and status flags.
- **STC (Set Carry):** Sets the Carry Flag (CF = 1).
- **CLC (Clear Carry):** Clears the Carry Flag (CF = 0).
- **CMC (Complement Carry):** Inverts the Carry Flag.
- **STD (Set Direction):** Sets DF = 1. String instructions (like `MOVSB`) will now auto-decrement memory pointers.
- **CLD (Clear Direction):** Clears DF = 0. String instructions will now auto-increment pointers.
- **STI (Set Interrupt):** Sets IF = 1. Enables all maskable hardware interrupts.
- **CLI (Clear Interrupt):** Clears IF = 0. Disables all maskable hardware interrupts.

**2. Machine Control Instructions:**
These control the execution flow and bus operations of the microprocessor.
- **HLT (Halt):** Completely stops instruction execution. The processor enters a sleep state until a hardware interrupt wakes it up.
- **WAIT:** Causes the processor to pause until the `TEST'` pin goes low. Crucial for syncing the 8086 with slower coprocessors like the 8087 Math chip.
- **NOP (No Operation):** The processor does literally nothing for 3 clock cycles. Used to create small microsecond delays or pad empty spaces in memory.
- **LOCK:** A prefix instruction. When placed before another instruction, it pulls the `LOCK'` pin low, preventing other processors from touching the shared memory bus.

> **Real-Life Analogy:** `NOP` is like tapping your fingers on a desk waiting for time to pass. `CLI` (Clear Interrupts) is putting a "Do Not Disturb" sign on your door so nobody can interrupt your work.

**OR**

#### 7(b) Explain the pin configuration of 8085 microprocessor.

The 8085 is a 40-pin IC. The pins are classified into specific functional groups:

```mermaid
graph LR
    PINS["8085 40-Pin IC"]
    PINS --> AD["Address/Data: AD0-AD7 (Pins 12-19)"]
    PINS --> A["Address: A8-A15 (Pins 21-28)"]
    PINS --> CTRL["Control: RD, WR, ALE, IO/M"]
    PINS --> CLK["Power/Clock: Vcc, GND, X1, X2, CLK OUT"]
    PINS --> INT["Interrupts: TRAP, RST 7.5, RST 6.5, RST 5.5, INTR"]
    PINS --> SER["Serial: SID, SOD"]
```

**Key Pin Explanations:**
1. **AD0-AD7 (Multiplexed Address/Data Bus):** To save physical pins on the chip, these 8 pins serve a dual purpose. During the first clock cycle, they carry the lower 8 bits of the address. In the next cycles, they carry 8-bit data.
2. **ALE (Address Latch Enable):** An output pulse used to "latch" or save the address from the AD0-AD7 lines into an external chip (like a 74LS373) before those lines switch to becoming data lines.
3. **RD' and WR':** Active-low signals indicating a Read or Write operation.
4. **IO/M':** Status signal indicating whether the CPU is talking to an I/O Port (High) or RAM Memory (Low).
5. **READY:** An input pin used by slow peripherals (like an old printer). If the printer pulls READY low, the 8085 pauses and inserts "Wait States" until the printer is ready to catch up.
6. **X1, X2:** Connected to the external crystal oscillator to drive the internal clock.

> **Real-Life Analogy:** The **AD0-AD7 multiplexed bus** is like a convertible couch. Sometimes it's a bed (Address), sometimes it's a sofa (Data), saving space in a small apartment (40-pin chip constraint).

---

#### 8(a) Write an assembly language program to find the largest number in an array of 8-bit numbers.

```assembly
ASSUME CS:CODE, DS:DATA

DATA SEGMENT
    ARRAY DB 12H, 45H, 08H, 89H, 23H  ; Array of 5 numbers
    COUNT EQU 05H                     ; Total numbers in array
    LARGE DB ?                        ; Variable to store result
DATA ENDS

CODE SEGMENT
START:
    MOV AX, DATA       
    MOV DS, AX         ; Initialize Data Segment

    LEA SI, ARRAY      ; Point SI to the start of the array
    MOV CX, COUNT      ; Load the count of elements into CX
    DEC CX             ; We do N-1 comparisons for N elements

    MOV AL, [SI]       ; Step 1: Load the first element. ASSUME it is the largest.
    INC SI             ; Point to the second element

COMPARE_LOOP:
    CMP AL, [SI]       ; Step 2: Compare AL (Largest) with next element [SI]
    JNC SKIP_UPDATE    ; If AL >= [SI] (No Carry), jump to SKIP_UPDATE

    ; If AL < [SI] (Carry generated), we found a new larger number!
    MOV AL, [SI]       ; Step 3: Update AL with the new largest number

SKIP_UPDATE:
    INC SI             ; Point to the next element in the array
    LOOP COMPARE_LOOP  ; Decrement CX. If CX != 0, jump to COMPARE_LOOP

    ; Loop finishes when all elements are checked. Largest is safely in AL.
    LEA DI, LARGE      
    MOV [DI], AL       ; Store the absolute largest number in memory

    MOV AH, 4CH        ; Terminate the program
    INT 21H
CODE ENDS
END START
```

**Detailed Explanation:**
The program assumes the first element is the largest and loads it into the `AL` register. It then loops through the rest of the array, comparing `AL` with each subsequent memory location. The `CMP` instruction internally subtracts the memory operand from `AL`. If the memory operand is larger, a borrow (Carry) is generated. We check this with `JNC` (Jump if No Carry). If a carry exists, it means our assumption was wrong, and it updates `AL` with the newly found larger number.

> **Real-Life Analogy:** Imagine holding a "Largest Pumpkin" contest. You pick up the first pumpkin (AL). You walk down the line of pumpkins (the Array). You compare your pumpkin to the next one on the table. If the one on the table is heavier (Carry generated), you put yours down and pick up the heavier one. By the time you reach the end of the table, you are guaranteed to be holding the heaviest pumpkin.

**OR**

#### 8(b) Explain the vectored interrupts of 8085 microprocessor.

Vectored interrupts are interrupts that automatically transfer the program control to a specific, predefined memory location (the **vector address**) when they are acknowledged. The microprocessor does not need external hardware to supply the memory address via the data bus.

The 8085 has four hardware vectored interrupts: TRAP, RST 7.5, RST 6.5, and RST 5.5. 

**Vector Address Calculation Formula:**
For the `RST N` interrupts, the vector address is calculated by multiplying `N` by 8, and converting the result into a 16-bit hexadecimal address.
*(Example for RST 7.5: 7.5 * 8 = 60. In hexadecimal, 60 is `003CH`)*

**1. TRAP (Also known as RST 4.5):**
- **Vector Address:** `0024H` (4.5 * 8 = 36 = 24H)
- **Characteristics:** It is the highest priority interrupt and is Non-Maskable. It is both edge and level triggered. Used for catastrophic events like power failures. The processor immediately vectors to `0024H` to execute emergency code (like saving critical data to EEPROM).

**2. RST 7.5:**
- **Vector Address:** `003CH`
- **Characteristics:** Second highest priority. Maskable. Uniquely, it is **positive-edge triggered**. The request is latched internally by a flip-flop, meaning the interrupting device only needs to send a very short voltage pulse, not hold it high.

**3. RST 6.5:**
- **Vector Address:** `0034H`
- **Characteristics:** Third priority. Maskable and level-triggered.

**4. RST 5.5:**
- **Vector Address:** `002CH`
- **Characteristics:** Fourth priority. Maskable and level-triggered.

**The Execution Process:**
When a vectored interrupt (e.g., RST 7.5) occurs and is unmasked (enabled):
1. The 8085 finishes its current instruction.
2. It **pushes** the current Program Counter (PC) value onto the stack to save the return address.
3. It disables further maskable interrupts (clears the Interrupt Enable flip-flop).
4. It loads the PC with the hardcoded vector address (`003CH`) and begins executing the ISR from that location.
5. At the end of the ISR, an `RET` instruction **pops** the original return address back into the PC, seamlessly resuming the main program.

> **Real-Life Analogy:** Vectored interrupts are like pressing a speed-dial button on your phone. You don't need to look up or type the number (Vector Address is hardcoded). You press "Button 1" (RST 7.5), and the phone automatically dials your Mom (`003CH`). INTR, on the other hand, is like someone handing you a piece of paper with a number on it, and you having to manually type it in.

---
*Good luck with your exam! Review the real-life analogies, practice writing the ALPs without looking, and memorize the flow of the architectural block diagrams.*
