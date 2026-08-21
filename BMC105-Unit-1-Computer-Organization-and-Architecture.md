# BMC105 — Computer Organization & Architecture

## Unit 1: Introduction, Buses, Registers, Processor Organization & Addressing Modes

> Complete beginner-friendly and exam-oriented notes.

---

## Table of Contents

1. [Unit Overview](#unit-overview)
2. [Introduction to Computer Organization & Architecture](#introduction-to-computer-organization--architecture)
3. [Functional Units of a Digital Computer](#functional-units-of-a-digital-computer)
4. [Interconnection of Functional Units](#interconnection-of-functional-units)
5. [Buses](#buses)
6. [Bus Architecture](#bus-architecture)
7. [Types of Buses](#types-of-buses)
8. [Bus Arbitration](#bus-arbitration)
9. [Registers](#registers)
10. [Register Transfer](#register-transfer)
11. [Bus Transfer](#bus-transfer)
12. [Memory Transfer](#memory-transfer)
13. [Processor Organization](#processor-organization)
14. [General Register Organization](#general-register-organization)
15. [Stack Organization](#stack-organization)
16. [Addressing Modes](#addressing-modes)
17. [Important Comparisons](#important-comparisons)
18. [Numerical / Conceptual Examples](#numerical--conceptual-examples)
19. [Exam-Oriented Section](#exam-oriented-section)
20. [Quick Revision](#quick-revision)
21. [Glossary](#glossary)
22. [Common Mistakes Students Make](#common-mistakes-students-make)
23. [What You Should Know After Completing This Unit](#what-you-should-know-after-completing-this-unit)

---

## Unit Overview

### What this unit is about

This unit introduces the **building blocks of a digital computer** — how the CPU, memory, and input/output devices are organized, how they talk to each other using **buses**, how data moves between **registers**, and how the **CPU interprets addresses** in an instruction using **addressing modes**.

By the end of this unit you will understand not just *what* a CPU is, but *how* it actually moves bits between memory, registers, and the ALU to execute a single instruction.

### Why Computer Organization is important

* It explains what actually happens **inside** the computer when a program runs — not just how to write code.
* It helps you understand **performance** — why some operations are faster than others.
* It is the foundation for later subjects: microprocessors, operating systems, compiler design, and computer architecture.
* Every programmer eventually benefits from knowing how registers, memory access, and instruction execution really work.

### Computer Organization vs Computer Architecture

These two terms are often confused. It is important to know the difference for exams.

| Aspect | Computer Architecture | Computer Organization |
|---|---|---|
| Focus | **What** the system does (functional behaviour visible to the programmer) | **How** the system implements that behaviour (hardware-level details) |
| Deals with | Instruction sets, addressing modes, data types, registers visible to programmer | Circuit design, control signals, buses, memory technology |
| Example question | "Does the CPU support indirect addressing?" | "How is indirect addressing implemented in hardware?" |
| Nature | Logical / conceptual view | Physical / structural view |
| Also called | Programmer's view | Hardware designer's view |

> **In Simple Words:** Architecture is the *blueprint* (what a building will have — rooms, doors). Organization is the *construction* (how the walls, wiring, and plumbing are actually built).

### Learning Objectives

After studying this unit, you should be able to:

- Identify and explain the functional units of a digital computer.
- Explain how these units are interconnected using buses.
- Differentiate between data bus, address bus, and control bus.
- Explain bus arbitration and its techniques.
- Understand registers and how data moves between them (register transfer language).
- Explain memory read/write operations.
- Understand processor organization and general register organization.
- Explain stack organization (push/pop) with examples.
- Identify and apply different addressing modes, and calculate the Effective Address (EA).

### Prerequisites

* Basic understanding of number systems (binary, decimal, hexadecimal).
* Basic idea of what a CPU, RAM, and input/output device are.
* No prior knowledge of computer architecture is required — everything is explained from zero.

### Roadmap of the Unit

```text
Digital Computer
      ↓
Functional Units
      ↓
CPU + Memory + I/O
      ↓
Interconnection
      ↓
Buses
      ↓
Data Transfer (Register / Bus / Memory Transfer)
      ↓
Processor Organization
      ↓
Registers + Stack + Addressing Modes
```

---

## Introduction to Computer Organization & Architecture

### Definition

> **Technical Definition:** A digital computer is an electronic device that accepts data as input, processes it according to a set of stored instructions (a program), and produces output — all using binary (0/1) signals.

> **In Simple Words:** A computer is a machine that takes input, follows instructions to work on that input, and gives you a result.

### Why is it needed?

Computers automate calculation and data processing tasks that would be slow, error-prone, or impossible for humans to do manually at scale — from simple arithmetic to complex simulations.

### How does it work? (High Level)

1. Data and instructions are entered through an **input unit**.
2. They are stored in the **memory unit**.
3. The **control unit** fetches instructions one by one and decodes them.
4. The **ALU** performs the actual calculations/logic operations.
5. Results are sent to the **output unit** or stored back in memory.

### Key Points

- A computer works on the **stored program concept** (also called the **von Neumann model**): both data and instructions are stored in the same memory.
- All processing internally happens in **binary**.
- The CPU repeatedly performs a **fetch–decode–execute cycle**.

### Exam Point

Be ready to draw the basic block diagram of a digital computer and label all functional units — this is one of the most commonly asked diagram-based questions.

---

## Functional Units of a Digital Computer

A digital computer is made up of five classical functional units, working together to process data.

### Overview Diagram

```text
                +----------------+
                |   Input Unit   |
                +-------+--------+
                        |
                        v
+------------------------------------------------+
|                  COMPUTER                       |
|                                                  |
|  +-------------+      +--------------------+    |
|  | Memory Unit |<---->|        CPU         |    |
|  +-------------+      | +------+ +-------+ |    |
|                       | | ALU  | |  CU   | |    |
|                       | +------+ +-------+ |    |
|                       |    Registers        |   |
|                       +--------------------+    |
|                                                  |
+-------------------------+------------------------+
                          |
                          v
                 +----------------+
                 |  Output Unit   |
                 +----------------+
```

**Explanation of the diagram:**
- The **Input Unit** feeds data/instructions into the computer.
- The **Memory Unit** stores this data and the program instructions.
- The **CPU** (containing the **ALU**, **Control Unit**, and **Registers**) fetches instructions from memory, decodes them, and executes them, often reading/writing data back to memory.
- The **Output Unit** presents the final result to the user.
- The double-headed arrow between Memory and CPU shows that data flows **both ways** — the CPU reads from and writes to memory.

### 1. Input Unit

**Definition:** The input unit is the hardware component responsible for accepting data and instructions from the outside world and converting them into a machine-readable (binary) form.

**In Simple Words:** It's how you "talk" to the computer — keyboard, mouse, scanner, microphone.

**Why is it needed?** Without an input unit, the computer would have no way to receive data or commands from a user.

**How does it work?** The device converts a physical action (keypress, mouse movement) into electrical signals, which are converted into binary data and sent to memory.

**Example:** Typing "25 + 30" on a keyboard sends this data into computer memory for processing.

**Key Points**
- Converts human-understandable data into machine-understandable (binary) data.
- Examples: keyboard, mouse, scanner, joystick, microphone.

**Exam Point:** Just be able to name the unit's function in one line — "accepts data/instructions and converts them to binary form."

### 2. Memory Unit

**Definition:** The memory unit stores data, intermediate results, and program instructions, both before and during processing.

**In Simple Words:** Memory is the computer's "storage shelf" — it holds everything the CPU needs to read or write.

**Why is it needed?** The CPU is very fast but has no place to hold large amounts of data by itself; memory provides that storage space.

**How does it work?** Memory is organized into **addressable locations** (like numbered boxes). The CPU sends an **address** to memory to read from or write to a specific location.

**Example:** When you open a program, its instructions are loaded from disk into main memory (RAM) so the CPU can access them quickly.

**Key Points**
- Two broad types: **Primary memory** (RAM, cache — fast, volatile) and **Secondary memory** (hard disk, SSD — slow, non-volatile).
- Memory is measured in bytes (KB, MB, GB, TB).
- Each memory location has a unique **address**.

**Exam Point:** Remember the difference between primary and secondary memory, and that memory size relates directly to the address bus width (explained later).

### 3. Arithmetic Logic Unit (ALU)

**Definition:** The ALU is the part of the CPU that performs all arithmetic operations (addition, subtraction, etc.) and logical operations (AND, OR, NOT, comparisons).

**In Simple Words:** The ALU is the "calculator" inside the CPU.

**Why is it needed?** All computation — from simple addition to complex decision-making (if/else) — ultimately reduces to arithmetic and logic operations that only the ALU can perform.

**How does it work?** The ALU takes operands (values) from registers, performs the operation specified by the control unit, and places the result back in a register.

**Example:** To compute `5 + 3`, the CPU loads 5 and 3 into registers, the ALU adds them, and the result `8` is stored in another register.

**Key Points**
- Performs arithmetic operations: add, subtract, multiply, divide (in some CPUs).
- Performs logical operations: AND, OR, NOT, XOR, comparisons.
- Works closely with registers — operands come from and results go to registers.

**Exam Point:** ALU never talks directly to memory — it always works through registers.

### 4. Control Unit (CU)

**Definition:** The control unit directs and coordinates the activities of all other units in the computer by generating control signals.

**In Simple Words:** The control unit is the "manager" — it doesn't do the calculations itself, but it tells every other unit what to do and when.

**Why is it needed?** Without coordination, the ALU, memory, and I/O devices wouldn't know when to act — the CU ensures instructions execute in the correct order.

**How does it work?** The CU fetches an instruction from memory, decodes what operation it represents, and then generates the necessary control signals (e.g., "read memory now," "enable ALU addition") to execute it.

**Example:** When executing `ADD R1, R2`, the CU generates signals to fetch R1 and R2's values, tells the ALU to perform addition, and directs the result to be stored.

**Key Points**
- Generates timing and control signals for all units.
- Implements the **fetch–decode–execute cycle**.
- Does not perform data processing itself (that's the ALU's job).

**Exam Point:** CPU = ALU + Control Unit + Registers. Don't confuse the CU with the ALU — CU controls, ALU computes.

### 5. Output Unit

**Definition:** The output unit converts the computer's processed (binary) results into a human-readable form.

**In Simple Words:** It's how the computer "shows" you the answer — monitor, printer, speaker.

**Why is it needed?** Without it, results of processing would remain in binary form inside the machine, useless to a human user.

**How does it work?** Processed binary data is converted by the output device into visual, audio, or printed form.

**Example:** After calculating `25 + 30 = 55`, the monitor displays "55" on the screen.

**Key Points**
- Converts binary results into human-readable output.
- Examples: monitor, printer, speaker, plotter.

**Exam Point:** Symmetric with the input unit — input converts human data → binary; output converts binary → human-readable form.

### 6. Central Processing Unit (CPU)

**Definition:** The CPU is the "brain" of the computer, composed of the ALU, the Control Unit, and a set of registers, responsible for executing instructions.

**In Simple Words:** The CPU is where all the actual "thinking" (processing) of the computer happens.

**Why is it needed?** It is the central component that fetches, decodes, and executes every instruction in a program.

**How does it work?** It continuously repeats the **fetch–decode–execute cycle**:
1. **Fetch** the next instruction from memory (using PC and MAR/MDR).
2. **Decode** the instruction (Control Unit interprets it).
3. **Execute** the instruction (ALU performs the operation, or data moves between registers/memory).

**Example:** Running any program — a calculator app, a game, a word processor — involves the CPU repeatedly fetching, decoding, and executing millions of instructions per second.

**Key Points**
- CPU = ALU + Control Unit + Registers.
- Speed measured in Hz (clock cycles per second), e.g., GHz.
- The term "processor" is often used interchangeably with CPU (see comparison table later).

**Exam Point:** Be ready to draw and label CPU internals (ALU, CU, Registers) as part of the overall computer block diagram.

### 7. Registers

**Definition:** Registers are small, extremely fast storage locations inside the CPU used to hold data, addresses, or instructions temporarily during processing.

**In Simple Words:** Registers are the CPU's own "scratchpad" — much smaller than memory, but far faster.

**Why is it needed?** Fetching data from main memory is slow compared to the CPU's processing speed; registers provide near-instant access to the data currently being worked on.

**How does it work?** The CPU loads values into registers, the ALU operates on register contents, and results are stored back in registers (or memory).

**Example:** During `R1 ← R2 + R3`, R2 and R3 are registers holding operands, and R1 is a register that will hold the result.

**Key Points**
- Much faster than main memory, but very limited in number and size.
- Different registers serve different purposes (PC, IR, MAR, MDR, Accumulator, etc.) — explained in detail in the [Registers](#registers) section.

**Exam Point:** Registers are covered in far more depth later in this unit — this is just an introductory mention as a functional unit.

### Relationship Between All Units

```mermaid
flowchart LR
    Input[Input Unit] --> Memory[Memory Unit]
    Memory <--> CPU[CPU: ALU + CU + Registers]
    CPU --> Output[Output Unit]
    Memory --> Output
```

- **Input → Memory:** Data/instructions enter and are stored.
- **Memory ↔ CPU:** The CPU fetches instructions/data from memory and writes results back.
- **CPU → Output:** Processed results are sent out.
- All communication between these units happens through **buses** — explained next.

---

## Interconnection of Functional Units

### Why functional units need interconnection

The CPU, memory, and I/O devices are separate physical/logical units — they must be **connected** so that data, addresses, and control information can flow between them. Without interconnection, the CPU could never read a program from memory or send a result to a printer.

### Real-life analogy

> Computer components communicate with each other like departments in an organization communicating through a common communication system (e.g., an office intercom/network). Just as the sales department doesn't build a private wire to every other department but uses a shared communication channel, computer components share a common set of wires called a **bus** instead of having a dedicated wire between every pair of components.

### Communication Between CPU, Memory and I/O

When the CPU wants to read a value from memory, three types of information must be exchanged:

1. **Address signals** — CPU tells memory/I/O *which* location it wants to access.
2. **Data signals** — the actual value being transferred.
3. **Control signals** — CPU tells the device *what to do* (read or write) and *when* (timing).

```text
        Address Signals
CPU  ------------------->  Memory / I/O
        Data Signals
CPU  <------------------>  Memory / I/O
        Control Signals
CPU  ------------------->  Memory / I/O
```

### Data Flow Summary

| Signal Type | Direction | Purpose |
|---|---|---|
| Address | CPU → Memory/I/O | Specifies which location to access |
| Data | CPU ↔ Memory/I/O | Carries the actual value being read/written |
| Control | CPU → Memory/I/O (mostly) | Specifies the operation (read/write) and timing |

### Key Points

- Interconnection is achieved practically through **buses** (shared communication paths), not individual dedicated wires.
- Three categories of signals flow over these interconnections: address, data, control.

### Exam Point

A very common short-answer question: *"Why is interconnection needed between functional units?"* — Answer using the idea that units must exchange address, data, and control information to cooperate in executing instructions.

---

## Buses

### Definition

> **Technical Definition:** A bus is a set of parallel wires (lines) that provides a common communication pathway between two or more components of a computer system, over which data, addresses, or control signals travel.

> **In Simple Words:** A bus is like a shared highway that lets the CPU, memory, and I/O devices exchange information without needing a separate direct wire between every pair of devices.

### Purpose of a Bus

- To allow multiple components (CPU, memory, I/O devices) to communicate using a **common set of shared lines**, rather than a huge number of dedicated point-to-point wires.
- To standardize and simplify the design of computer systems.

### Why Buses Are Required

If every component needed a dedicated connection to every other component, the number of wires would grow extremely fast, making systems complex, expensive, and hard to expand. A shared bus solves this by letting many devices use the same lines (at different times, or with proper coordination).

### How a Bus Works

- At any given moment, information (address/data/control) is placed onto the bus lines by one device (the **sender**) and picked up by another device (the **receiver**).
- Because the bus is *shared*, only one device is normally allowed to "drive" (write onto) a given bus at a time — this is managed via **bus arbitration** (explained later).

### Bus Lines

Each individual wire in a bus is called a **line**. A group of lines together carries a multi-bit value (e.g., 32 lines together carry a 32-bit address).

### Bus Width

**Definition:** The number of lines (wires) in a bus — determines how many bits can be transferred simultaneously.

**Example:** A 32-bit data bus has 32 parallel lines and can transfer 32 bits (4 bytes) in one go.

### Bus Speed

**Definition:** The rate (in Hz) at which the bus can transfer data — i.e., how many transfer cycles occur per second.

### Bus Bandwidth

**Definition:** The maximum rate of data transfer across the bus, usually measured in bytes per second (or MB/s, GB/s).

$$
\text{Bandwidth} = \text{Bus Width (bytes)} \times \text{Bus Speed (transfers/sec)}
$$

**Example:** A bus with a width of 4 bytes (32 bits) operating at 100 million transfers/second has a bandwidth of:

$$
4 \text{ bytes} \times 100{,}000{,}000 = 400{,}000{,}000 \text{ bytes/sec} = 400 \text{ MB/s}
$$

### Basic Bus Diagram

```text
CPU
 |
 +---------------- BUS ----------------+
 |                                      |
Memory                                 I/O
```

**Explanation:** The CPU, Memory, and I/O devices are all connected to the same shared bus. Any device can send information to any other device over this common pathway (with proper arbitration/control).

### Key Points

- A bus = a shared group of wires for communication.
- Bus width determines how many bits move at once; bus speed determines how many such transfers happen per second; bandwidth combines both.
- Buses reduce wiring complexity compared to point-to-point connections.

### Exam Point

Be ready to state the formula: **Bandwidth = Bus Width × Bus Speed**, and to explain why buses reduce the number of required connections.


---

## Bus Architecture

### Definition

**Bus architecture** refers to the way buses are organized/arranged to interconnect the CPU, memory, and I/O devices in a computer system.

### Single Bus Architecture

**Definition:** A system in which **one common bus** is used to connect the CPU, memory, and all I/O devices. All data, address, and control information travels over this single shared set of lines.

```text
        +-----+     +--------+     +-----+
        | CPU |     | Memory |     | I/O |
        +--+--+     +---+----+     +--+--+
           |             |            |
           +-------------+------------+
                 Single Common Bus
```

**Advantages**
- Simple design, low cost.
- Easy to add new devices (just connect to the same bus).

**Disadvantages**
- Only **one transfer** can happen at a time (bus is a shared, exclusive resource) — creates a bottleneck.
- Speed is limited by the slowest device sharing the bus.

### Multiple Bus Architecture

**Definition:** A system that uses **more than one bus** (e.g., separate buses for memory and I/O, or separate high-speed and low-speed buses) to allow **multiple simultaneous transfers**.

```text
        +-----+        +--------+
        | CPU |------->| Memory |   (Memory Bus)
        +--+--+        +--------+
           |
           |------->  +-----+
                       | I/O |      (I/O Bus)
                       +-----+
```

**Advantages**
- Higher performance — multiple transfers can occur in parallel (e.g., CPU-memory transfer while an I/O operation happens on a separate bus).
- Reduces bottleneck compared to single bus.

**Disadvantages**
- More complex and costlier design.
- Requires more control logic to manage multiple buses.

### Common Bus System

**Definition:** A bus system where **multiple registers** share the same set of bus lines, and only one register can place its content onto the bus at any given time, controlled via selection lines (often using multiplexers or tri-state buffers).

**In Simple Words:** Instead of connecting every register to every other register with separate wires, all registers connect to one common bus; a "selector" decides which register's data goes onto the bus at each moment.

*(A common bus system is discussed further under [General Register Organization](#general-register-organization).)*

### Single Bus vs Multiple Bus — Comparison

| Aspect | Single Bus | Multiple Bus |
|---|---|---|
| Number of shared paths | One | More than one |
| Simultaneous transfers | Not possible (one at a time) | Possible |
| Cost | Lower | Higher |
| Complexity | Simple | More complex |
| Performance | Lower (bottleneck) | Higher |
| Example use | Simple/small systems | High-performance systems |

### Exam Point

A frequently asked question: *"Differentiate between single bus and multiple bus architecture."* Use the table above; mention the bottleneck problem of single bus as the key disadvantage.

---

## Types of Buses

A computer bus is generally divided into three types based on the kind of information it carries.

### Data Bus

**Definition:** The set of lines used to transfer actual data (operands, results, instructions) between the CPU, memory, and I/O devices.

**Purpose:** Carries the *content* being read from or written to memory/I/O.

**Direction:** **Bidirectional** — data can flow from CPU to memory (write) or from memory to CPU (read).

**Bus Width:** Determines how many bits of data can be moved at once (e.g., a 32-bit data bus moves 4 bytes per transfer).

**Example:** When the CPU reads the value stored at a memory location, that value travels to the CPU over the data bus.

### Address Bus

**Definition:** The set of lines used by the CPU to specify *which* memory location or I/O device it wants to access.

**Purpose:** Carries the address, not the actual data.

**Direction:** **Unidirectional** — normally the CPU generates addresses and sends them out to memory/I/O (memory does not send addresses back to the CPU).

**Address Width and Relationship with Memory Capacity:** The number of lines in the address bus directly determines the maximum number of memory locations that can be addressed.

$$
\text{Number of addressable locations} = 2^{n}
$$

where `n` is the number of address bus lines (bits).

**Example:** If a processor has a **16-bit address bus**:

$$
\text{Number of addressable locations} = 2^{16} = 65{,}536 \text{ locations}
$$

This means the processor can uniquely address 65,536 distinct memory locations (commonly written as 64K).

### Control Bus

**Definition:** The set of lines used to carry control and timing signals that coordinate and synchronize operations between the CPU, memory, and I/O devices.

**Purpose:** Tells devices *what kind of operation* is happening and *when*.

**Common Control Bus Signals:**

| Signal | Purpose |
|---|---|
| Read | Tells memory/I/O to place data onto the data bus (CPU is reading) |
| Write | Tells memory/I/O to accept data from the data bus (CPU is writing) |
| Interrupt | Signal from a device to the CPU requesting attention/service |
| Clock | Provides timing pulses to synchronize all operations |
| Reset | Restarts the system/CPU to a known initial state |
| Bus Request | A device asks for control of the bus |
| Bus Grant | The CPU/arbiter grants bus control to the requesting device |

### Comparison Table: Data Bus vs Address Bus vs Control Bus

| Bus | Purpose | Typical Direction | Example |
|---|---|---|---|
| Data Bus | Carries actual data/operands/results | Bidirectional | 32-bit value being read from memory |
| Address Bus | Carries the memory/I/O address to be accessed | Unidirectional (CPU → Memory/I/O) | 16-bit address specifying a memory location |
| Control Bus | Carries control/timing signals (read, write, interrupt, clock) | Mixed (mostly CPU → devices, some device → CPU e.g. interrupt) | "Read" signal telling memory to output data |

### Key Points

- Data bus = **what** is being moved.
- Address bus = **where** it is being moved from/to.
- Control bus = **how/when** the movement happens.
- Address bus width directly limits maximum addressable memory: $2^n$ locations for an n-bit address bus.

### Exam Point

A classic numerical question: *"If the address bus is n bits wide, how many memory locations can be addressed?"* Answer: $2^n$. Practice with different values of n (e.g., 8, 16, 20, 32 bits).

---

## Bus Arbitration

### What is Bus Arbitration?

**Definition:** Bus arbitration is the process of deciding **which device gets control of the (shared) bus** when multiple devices want to use it at the same time.

**In Simple Words:** Since a bus is shared, only one device can use it at a time. Bus arbitration is like a traffic controller deciding which car (device) gets to cross the intersection (bus) first.

### Why is it required?

Because a bus is a shared resource, if two or more devices tried to place data on the bus simultaneously, the signals would clash and get corrupted. Arbitration ensures **orderly, conflict-free access**.

### Key Terms

- **Bus Master:** The device that currently has control of the bus and can initiate data transfers on it.
- **Bus Request:** A signal sent by a device asking for control of the bus.
- **Bus Grant:** A signal sent (usually by the CPU or arbiter) permitting a device to become the bus master.

### What happens when multiple devices want to use the bus simultaneously?

Each device that wants to use the bus sends a **bus request**. The **arbiter** (a dedicated circuit, or the CPU itself) decides — based on some priority scheme — which device receives a **bus grant** and becomes the bus master. Once that device finishes, control can be given to the next requester.

### Real-life Analogy

> Imagine several people trying to use a single narrow road (the bus) at the same time. A traffic controller (the arbiter) decides who goes first, based on some rule — maybe whoever arrived first, or whoever has a higher-priority vehicle (like an ambulance).

### Centralized Arbitration

**Concept:** A single central arbiter (often part of the CPU or a dedicated controller) makes all bus-granting decisions.

#### Daisy Chain Arbitration

**Working:** All devices are connected in a series (chain). A single "bus grant" line passes through each device one by one. If a device wants the bus and receives the grant signal, it takes control and stops passing the signal further; otherwise, it passes the signal to the next device in the chain.

```text
CPU (Arbiter)
   |
   Grant Line
   v
Device 1 --> Device 2 --> Device 3 --> ...
```

**Advantages**
- Very simple to implement — needs very few control lines.
- Easy to add more devices to the chain.

**Disadvantages**
- Priority is fixed by physical position in the chain (device closest to the arbiter always has the highest priority).
- Slower — the grant signal may have to pass through many devices before reaching the one that needs it.
- If one device in the chain fails, devices after it may never receive the grant.

**Example:** In a chain of 4 devices, if Device 1 and Device 3 both request the bus, Device 1 gets it first (it is closer to the arbiter in the chain), because the grant signal reaches it first.

#### Centralized Parallel Arbitration

**Working:** Each device has its own dedicated bus-request line directly connected to a central arbiter (instead of a chain). The arbiter examines all requests simultaneously and grants the bus to one device (e.g., based on a fixed priority encoder).

```text
Device 1 ---request---\
Device 2 ---request----> [ Central Arbiter ] ---grant---> Selected Device
Device 3 ---request---/
```

**Advantages**
- Faster than daisy chaining — arbiter sees all requests at once, no signal propagation delay through a chain.
- Priority scheme can be more flexible (not tied to physical position).

**Disadvantages**
- Requires more wires (one request/grant pair per device), increasing hardware cost and complexity.

**Example:** With parallel arbitration, if Device 2 and Device 3 request simultaneously, the arbiter directly evaluates priority logic and grants the bus to the higher-priority device without waiting for signals to propagate through other devices.

### Distributed Arbitration

**Concept:** There is **no central arbiter**. Instead, every device on the bus participates in determining, collectively, which device gets access — often using a self-selection process based on unique priority numbers broadcast on shared arbitration lines.

**Working:** Each device that wants the bus places its identification/priority code onto shared arbitration lines. Every device compares the code on the lines with its own; the device with the highest priority code recognizes it has won and takes control of the bus.

**Advantages**
- No single point of failure (no central arbiter to fail).
- Can be faster in systems with many devices, since decision-making is distributed.

**Disadvantages**
- More complex logic required in **every** device (each must be able to participate in the arbitration decision).
- Requires more arbitration lines/wires compared to a simple centralized scheme.

### Comparison Table: Centralized vs Distributed Arbitration

| Aspect | Centralized Arbitration | Distributed Arbitration |
|---|---|---|
| Decision maker | One central arbiter | All devices collectively |
| Point of failure | Arbiter is a single point of failure | No single point of failure |
| Hardware complexity | Simpler devices, arbiter is complex | Every device needs arbitration logic |
| Types | Daisy chain, Parallel | — |
| Speed | Daisy chain slower, parallel faster | Generally fast, scales differently |

### Key Points

- Bus arbitration exists because the bus is a **shared, exclusive** resource.
- Centralized arbitration: one arbiter decides (daisy chain or parallel).
- Distributed arbitration: devices decide among themselves.

### Exam Point

Be ready to draw simple diagrams for daisy chain vs parallel arbitration and to list at least 2 advantages/disadvantages of each — this is a common long-answer question.

---

## Registers

### Definition

> **Technical Definition:** A register is a small, high-speed storage element inside the CPU, used to hold data, an instruction, or an address temporarily during processing.

> **In Simple Words:** A register is like a tiny, super-fast notepad that the CPU uses to jot down values it's currently working with.

### Why Registers are Required

The CPU operates far faster than main memory can supply data. Registers, being built directly into the CPU using very fast circuitry, allow the CPU to access frequently-used values almost instantly, avoiding constant (slow) trips to main memory.

### Register vs Memory

| Aspect | Register | Memory |
|---|---|---|
| Location | Inside the CPU | Outside the CPU (RAM) |
| Speed | Extremely fast | Slower compared to registers |
| Size/Capacity | Very small (a few bytes each, limited number) | Large (GBs) |
| Cost per bit | Very high | Lower |
| Access method | Directly addressed by name/number, very few in count | Addressed via address bus, huge number of locations |
| Purpose | Temporary storage for values currently being processed | General-purpose storage for programs and data |

### Register Size

A register's size is usually equal to the **word length** of the processor (e.g., a 32-bit processor typically has 32-bit registers), though special-purpose registers may differ.

### Register Organization

Registers inside a CPU are typically grouped into:
- **User-visible registers** — accessible/usable by the programmer (e.g., general-purpose registers).
- **Control and status registers** — used internally by the CPU to manage execution (e.g., PC, IR, flags).

### Common CPU Registers

#### Program Counter (PC)

**Definition:** Holds the address of the **next instruction** to be fetched from memory.

**Why needed:** Ensures the CPU always knows where to fetch the next instruction from, and is automatically incremented after each fetch (unless a branch/jump changes it).

#### Instruction Register (IR)

**Definition:** Holds the instruction that is **currently being executed** (decoded and processed) by the CPU.

**Why needed:** The Control Unit reads the IR to determine what operation to perform.

#### Memory Address Register (MAR)

**Definition:** Holds the address of the memory location that is about to be read from or written to.

**Why needed:** Acts as the "address holder" that gets sent out over the address bus to memory.

#### Memory Data/Buffer Register (MDR/MBR)

**Definition:** Holds the data that is being transferred to or from memory — i.e., the value just read from memory, or the value about to be written to memory.

**Why needed:** Acts as a temporary buffer between the CPU and memory during read/write operations.

#### Accumulator

**Definition:** A general-purpose register traditionally used to hold intermediate arithmetic/logic results during ALU operations.

**Why needed:** Many simple CPU designs use the accumulator as the default location where ALU results are stored.

#### General Purpose Registers (GPRs)

**Definition:** A set of registers that can be used for a variety of purposes — holding operands, intermediate results, or addresses — as directed by the program.

**Why needed:** Provide flexible, fast storage for a program's working data, reducing the need to access slower main memory repeatedly.

#### Stack Pointer (SP)

**Definition:** Holds the address of the **top of the stack** in memory.

**Why needed:** Needed to correctly perform push/pop operations on the stack (explained in detail in the [Stack Organization](#stack-organization) section).

#### Status/Flag Register

**Definition:** A register whose individual bits ("flags") indicate the outcome of the most recent ALU operation — e.g., Zero flag, Carry flag, Sign flag, Overflow flag.

**Why needed:** Enables the CPU to make decisions (e.g., conditional branches) based on the result of previous operations.

### Register Comparison Table

| Register | Purpose |
|---|---|
| PC | Holds address of the next instruction to be fetched |
| IR | Holds the instruction currently being executed |
| MAR | Holds the address of the memory location to be accessed |
| MDR | Holds the data being read from/written to memory |
| SP | Holds the address of the top of the stack |

### Key Points

- Registers are the CPU's fastest form of storage, but very limited in number.
- Each register type has a specific role in the fetch–decode–execute cycle.

### Exam Point

A very common question: *"Explain the function of PC, IR, MAR, and MDR in the fetch cycle."* Practice writing this as a short step-by-step sequence (see [Memory Transfer](#memory-transfer) section for the exact fetch sequence).

---

## Register Transfer

### Register Transfer Language (RTL)

**Definition:** Register Transfer Language is a symbolic (shorthand) notation used to precisely describe the movement of data between registers, and the micro-operations performed on that data, at the hardware level.

**In Simple Words:** RTL is a compact way of writing "what moves where" inside the CPU — much lower-level than a programming language like C or Python.

### Register Transfer Notation

The basic notation uses an arrow (←) to indicate the direction of data transfer.

```text
R2 ← R1
```

**What this means:** *"The content of register R1 is copied into register R2."* Note: R1's own content is **unchanged** — this is a copy operation, not a move that empties the source.

### Micro-operations

**Definition:** A micro-operation is an elementary hardware operation performed on the data stored in one or more registers during a single clock cycle — for example, a register transfer, a shift, an increment, or an ALU operation like addition.

**Examples:**

```text
R2 ← R1          (Register transfer: copy R1 into R2)
R3 ← R1 + R2      (Micro-operation: add R1 and R2, store result in R3)
```

> **Clarification:** These are **not** ordinary high-level programming statements (like `x = y + z;` in C). They represent the actual, low-level hardware actions — signals that cause specific registers to load specific values during a specific clock pulse — that occur *underneath* a high-level statement when it is compiled and executed.

### Register-to-Register Transfer

**How it works:** For a transfer like `R2 ← R1` to physically happen, a control signal must:
1. Enable R1's output onto an internal bus/path.
2. Enable R2's input to accept and latch the value from that bus, typically on the next clock pulse.

### Key Points

- RTL notation `←` always means "the value of the right-hand side is copied into the left-hand side register."
- Micro-operations are the smallest hardware-level building blocks of instruction execution.
- Multiple micro-operations combine to implement one machine instruction (e.g., `ADD` might involve several register transfers plus an ALU operation).

### Exam Point

Be comfortable writing and reading simple RTL statements such as `R1 ← R2 + R3` and explaining, in plain words, exactly what hardware action they represent.

---

## Bus Transfer

### What is Bus Transfer?

**Definition:** Bus transfer refers to the movement of data between registers (or between a register and memory/I/O) **via a shared bus**, rather than via direct dedicated wires between every pair of registers.

**In Simple Words:** Instead of wiring every register directly to every other register (which would need too many wires), all registers connect to a single shared bus; data moves onto the bus from a source register and off the bus into a destination register.

### Register-to-Bus Transfer

The content of a source register is placed ("loaded") onto the bus lines. In RTL, this is often shown as:

```text
BUS ← R1
```

**Meaning:** The content of R1 is placed onto the bus.

### Bus-to-Register Transfer

The value currently on the bus is loaded into a destination register:

```text
R2 ← BUS
```

**Meaning:** The value currently present on the bus is copied into R2.

### Common Bus System

**Definition:** A configuration where multiple registers share one set of bus lines, with **selection logic** (multiplexers or tri-state buffers) determining which single register's output is placed on the bus at any given time.

### How Multiple Registers Communicate Using a Common Bus

```text
   R1      R2      R3      R4
    \       |       |       /
     \      |       |      /
      \     |       |     /
       +----+---BUS-+----+
                |
        (Selection Lines choose which
         register drives the bus)
```

**Step-by-step example — transferring R1's content into R3 via a common bus:**

1. Selection lines are set to choose **R1** as the source.
2. R1's output is enabled onto the bus: `BUS ← R1`.
3. R3's input is enabled to accept the value from the bus: `R3 ← BUS`.
4. On the next clock pulse, R3 now holds the same value R1 had.

This can be summarized in RTL as simply: `R3 ← R1` (the bus is the *mechanism*, but is often omitted from the final simplified notation once the underlying detail is understood).

### Key Points

- A common bus avoids the need for direct wiring between every pair of registers.
- Only **one register** can drive (write to) the bus at a time; this is managed via **selection/control signals**, conceptually similar to bus arbitration but at a much smaller, internal scale.
- Multiple registers can *read* from the bus simultaneously, but only one can *write* to it at a time.

### Exam Point

Remember: register-to-bus transfer writes onto the bus; bus-to-register transfer reads from the bus. A common bus system question often asks you to explain how N registers can be connected using log₂(N) selection lines via a multiplexer — know this conceptually even if the detailed multiplexer circuit is not required.

---

## Memory Transfer

### Overview

Memory transfer refers to moving data between the CPU and main memory — specifically, **memory read** and **memory write** operations — using the MAR, MDR, address bus, data bus, and control bus.

### Key Registers Involved

- **MAR (Memory Address Register):** Holds the address of the memory location to be accessed.
- **MDR/MBR (Memory Data/Buffer Register):** Holds the data being transferred to/from memory.

### Memory Read Operation

**Definition:** The process by which the CPU retrieves (reads) the content of a specified memory location.

**Step-by-step:**

1. The CPU places the desired memory address into the **MAR**.
2. The address is sent out over the **address bus** to memory.
3. The CPU activates the **Read** control signal on the control bus.
4. Memory locates the addressed location and places its content onto the **data bus**.
5. The CPU copies the value from the data bus into the **MDR**.
6. The value in the MDR can then be moved into another CPU register as needed.

**Diagram:**

```text
CPU
 ↓
MAR ← Address
 ↓
Memory Read (control signal activated)
 ↓
Memory (locates addressed location)
 ↓
MDR ← Data (from data bus)
 ↓
CPU Register ← MDR
```

**RTL Notation for Memory Read:**

```text
MAR ← Address
Read
MDR ← M[MAR]
```

Here, `M[MAR]` means "the memory location whose address is held in MAR."

### Memory Write Operation

**Definition:** The process by which the CPU stores (writes) a value into a specified memory location.

**Step-by-step:**

1. The CPU places the target memory address into the **MAR**.
2. The address is sent out over the **address bus**.
3. The CPU places the value to be written into the **MDR**.
4. The value is sent out over the **data bus**.
5. The CPU activates the **Write** control signal on the control bus.
6. Memory stores the value from the data bus into the addressed location.

**RTL Notation for Memory Write:**

```text
MAR ← Address
MDR ← Data
Write
M[MAR] ← MDR
```

### Key Points

- Memory read: address goes out first, then data comes back in.
- Memory write: both address and data go out; memory stores the data.
- MAR always carries the address; MDR always carries the data — in either direction.
- The address bus, data bus, and control bus are all used together in every memory access.

### Exam Point

A frequently asked long-answer question: *"Explain memory read and memory write operations with the help of a diagram."* Practice drawing both diagrams and writing the RTL notation from memory.

---

## Processor Organization

### Meaning of Processor Organization

**Definition:** Processor organization refers to the internal arrangement and interconnection of the components inside the CPU — the ALU, registers, control unit, and internal buses/data paths — that together enable the CPU to execute instructions.

**In Simple Words:** While "functional units" describes the computer at a high level (CPU, memory, I/O), processor organization zooms **inside the CPU** to see how its own internal parts are arranged and connected.

### Internal Organization of the CPU

A typical CPU's internal organization includes:

- **ALU:** Performs arithmetic and logic operations.
- **Registers:** Store operands, addresses, and results (PC, IR, MAR, MDR, GPRs, SP, flags, etc.).
- **Control Unit:** Generates control signals to sequence operations correctly.
- **Internal Buses:** Connect registers, the ALU, and the control unit *inside* the CPU (distinct from the system bus that connects the CPU to memory/I/O).
- **Data Paths:** The specific routes data takes as it flows from one internal component to another during instruction execution.

```mermaid
flowchart TB
    subgraph CPU
        CU[Control Unit] --> ALU
        Regs[Registers: PC, IR, MAR, MDR, GPRs, SP, Flags] <--> ALU
        CU --> Regs
        ALU <--> IB[Internal Bus]
        Regs <--> IB
    end
    IB --> SystemBus[System Bus] --> MemIO[Memory / I/O]
```

### How These Components Work Together

For any instruction to execute, data must flow through a defined path:

1. The **Control Unit** fetches the instruction (using PC, MAR, MDR) and decodes it (loads it into IR).
2. Based on the decoded instruction, the CU generates control signals that select the correct **source registers**, route their values through the **internal bus/data path** to the **ALU**.
3. The **ALU** performs the required operation.
4. The result flows back through the data path into a **destination register** (or is sent to memory via MAR/MDR).

### Key Points

- Processor organization is about the CPU's **internal** structure, unlike the computer-wide functional units view.
- Internal buses/data paths are what allow registers and the ALU to actually exchange data on a cycle-by-cycle basis.
- The Control Unit's job is to orchestrate this flow correctly for every instruction.

### Exam Point

Be able to explain, in a short paragraph, how the ALU, registers, control unit, and internal buses cooperate to execute one instruction — this connects directly to the [General Register Organization](#general-register-organization) topic below.

---

## General Register Organization

### Overview

**Definition:** General register organization describes how a set of general-purpose registers (GPRs) is connected — usually via a **common bus** — to the ALU and to each other, so that operations like `R1 ← R2 + R3` can be carried out.

### Key Components

- **General-purpose registers (Register set):** A group of registers (e.g., R0, R1, R2, ... Rn) usable for various operand/result storage purposes.
- **Common bus:** Shared internal bus connecting all registers to the ALU.
- **ALU:** Performs the operation on values fed to it from the bus.
- **Control signals:** Determine which register acts as a source and which acts as the destination.
- **Source register / Destination register:** The source register supplies an operand; the destination register receives the result.
- **Register selection:** The mechanism (often via multiplexers, controlled by the Control Unit) that picks which register's value goes onto the bus at a given time.

### Conceptual Diagram

```text
        R0   R1   R2   R3   ...   Rn
         \    \    |    /          /
          \    \   |   /          /
           +----\--|--/----------+
                 \ | /
              Common Internal Bus
                 /   \
                /     \
           SRC1 MUX   SRC2 MUX
                \     /
                 \   /
                  ALU
                   |
             Result → Destination Register
```

**Explanation:** Multiple registers connect to the same common bus. Multiplexers (MUX) select which register supplies operand 1 and operand 2 to the ALU. The ALU output is written back into a chosen destination register, selected by control signals from the Control Unit.

### Example Operation: `R1 ← R2 + R3`

**Step-by-step:**

1. **Select R2** as the first source — the control unit sets selection lines so R2's value is placed on the "SRC1" input path to the ALU.
2. **Select R3** as the second source — similarly, R3's value is placed on the "SRC2" input path to the ALU.
3. **Send values to ALU** — R2 and R3's values now arrive at the ALU's two operand inputs.
4. **Perform addition** — the Control Unit signals the ALU to perform the ADD operation.
5. **Store result in R1** — the ALU's output is routed back over the bus/data path, and R1's input is enabled to latch this result on the next clock pulse.

### Role of Multiplexers / Control Signals

- **Multiplexers (MUX)** select, from among all available registers, exactly one register's output to send to a given ALU input (or to the bus).
- **Control signals**, generated by the Control Unit based on the decoded instruction, drive the selection inputs of these multiplexers, ensuring the *correct* registers act as source(s) and destination for each operation.

### Key Points

- All GPRs connect to a shared/common internal bus, avoiding a huge number of dedicated point-to-point wires.
- Only specific registers are "activated" (selected) as source/destination for a given micro-operation, controlled by the Control Unit.
- This organization directly supports RTL-style operations like `R1 ← R2 + R3`.

### Exam Point

Be ready to explain the `R1 ← R2 + R3` example step-by-step (source selection → ALU → destination) — this is one of the most commonly asked long-answer/diagram questions in this unit.

---

## Stack Organization

### What is a Stack?

**Definition:** A stack is a linear data structure that stores data based on the **LIFO (Last In, First Out)** principle — the last item added is the first one removed.

**In Simple Words:** Think of a stack like a pile of plates — you can only add (push) a new plate on top, and you can only remove (pop) the plate that is currently on top.

### LIFO Principle

**LIFO = Last In, First Out.** The most recently inserted element is always the first one to be removed.

### Stack Diagram

```text
Top
 ↓
+-----+
|  30 |   ← most recently pushed (will be popped first)
+-----+
|  20 |
+-----+
|  10 |   ← pushed first
+-----+
Bottom
```

### Stack Pointer (SP)

**Definition:** A register that always holds the address of the **current top** of the stack.

**Why needed:** The SP tells the hardware exactly where the next PUSH should place data, and where the next POP should read data from.

### PUSH Operation

**Definition:** Adds a new element onto the top of the stack.

**Step-by-step example (stack grows by incrementing then storing, a common convention):**

1. Increment the Stack Pointer: `SP ← SP + 1`
2. Store the new value at the location now pointed to by SP: `M[SP] ← Data`

**RTL Notation:**

```text
SP ← SP + 1
M[SP] ← DATA
```

**Example:** If the stack currently has `[10, 20]` with SP pointing to 20 (top), pushing `30`:
- `SP ← SP + 1` (SP now points one slot higher)
- `M[SP] ← 30` (30 is stored at the new top)
- Stack is now `[10, 20, 30]`, with 30 on top.

### POP Operation

**Definition:** Removes and returns the element currently at the top of the stack.

**Step-by-step example:**

1. Read the value at the location pointed to by SP: `DATA ← M[SP]`
2. Decrement the Stack Pointer: `SP ← SP − 1`

**RTL Notation:**

```text
DATA ← M[SP]
SP ← SP - 1
```

**Example:** Continuing from `[10, 20, 30]` with SP pointing to 30 (top):
- `DATA ← M[SP]` (DATA now holds 30)
- `SP ← SP − 1` (SP now points to 20, the new top)
- Stack is now `[10, 20]`.

> **Note:** The exact order of increment/decrement vs. store/read (and whether the stack grows upward or downward in memory) can vary between different processor designs — the core LIFO concept remains the same regardless of implementation detail.

### PUSH vs POP — Comparison

| Aspect | PUSH | POP |
|---|---|---|
| Action | Inserts a new element on top of the stack | Removes the top element from the stack |
| Effect on SP | SP is incremented (in this convention) | SP is decremented (in this convention) |
| Data flow | Data moves **into** memory (stack) | Data moves **out of** memory (stack) |
| RTL | `SP ← SP+1`, `M[SP] ← DATA` | `DATA ← M[SP]`, `SP ← SP-1` |

### Register Stack vs Memory Stack

- **Register Stack:** A stack implemented using a small, fixed set of high-speed registers inside the CPU — very fast but very limited in size.
- **Memory Stack:** A stack implemented as a reserved area within main memory, managed via the Stack Pointer — much larger capacity, but slower than a register stack.

### Stack-Based Processor

**Definition:** A processor architecture in which most instructions operate implicitly on the stack (using PUSH/POP) rather than referencing explicit general-purpose registers.

**Advantages**
- Instructions can be shorter, since operand locations don't need to be explicitly specified (they are implied to be on the stack).
- Naturally suits recursive/nested operations (e.g., expression evaluation, function calls).

**Disadvantages**
- Can be slower for certain operations compared to register-based operations, since stack accesses go through memory (for memory stacks).
- Less flexible for random access to arbitrary data compared to general-purpose registers.

### Applications of Stacks

- Evaluating arithmetic expressions (e.g., postfix/prefix expression evaluation).
- Managing function calls and returns (call stack), including storing return addresses and local variables.
- Implementing recursion.
- Undo mechanisms in software.

### Key Points

- Stack = LIFO structure.
- SP always points to the current top of the stack.
- PUSH adds to the top; POP removes from the top.
- Stacks may be implemented using dedicated registers (register stack) or reserved memory (memory stack).

### Exam Point

Practice tracing through a sequence of PUSH/POP operations step-by-step, showing the stack contents and SP value after each operation — this is a very common numerical/problem-based question.

---

## Addressing Modes

### What is an Addressing Mode?

**Definition:** An addressing mode is the method by which the **operand** of an instruction is specified — i.e., the rule that determines how the CPU calculates the **Effective Address (EA)** of the data to be used, based on the address field in the instruction.

**In Simple Words:** When an instruction says "ADD using this value," the addressing mode tells the CPU exactly *how* to interpret that value — is it the actual number? An address? An address stored somewhere else?

### Why Addressing Modes are Needed

- They provide **flexibility** — the same instruction format can access data in many different ways (constants, variables, arrays, pointers).
- They allow **efficient use of instruction bits** — instead of always storing a full memory address, shorter/more compact ways of referring to operands can be used.
- They support important programming constructs like arrays, pointers, loops, and stacks directly in hardware.

### Key Terms — Clearly Distinguished

```text
Address Field   → The literal bits stored in the instruction itself
Effective Address (EA) → The actual memory address ultimately used to access the operand
Operand         → The actual data value used in the operation
```

- The **address field** is just what's written in the instruction.
- The **Effective Address (EA)** is calculated from the address field (and possibly registers/memory), according to the addressing mode rule.
- The **operand** is the real value found at the Effective Address (or, in some modes, is the address field itself).

---

### 1. Immediate Addressing

**Definition:** The operand is specified **directly within the instruction itself** — no memory access is needed to fetch the operand.

**Effective Address (EA):** Not applicable — the operand *is* the address field itself.

**How it works:** The value to use is written directly as part of the instruction.

**Example instruction:** `MOV R1, #5` (Load the constant value 5 directly into R1)

**Step-by-step:** The CPU decodes the instruction and directly uses `5` as the operand — no memory lookup required.

**Advantages**
- Fastest — no extra memory access needed to fetch the operand.
- Simple hardware requirement.

**Disadvantages**
- Operand value is limited by the number of bits available in the instruction's address field (can't represent very large constants).
- Not useful for variable/changing data — only fixed constants.

**When useful:** Initializing registers or counters with fixed, known constant values.

---

### 2. Direct Addressing

**Definition:** The address field of the instruction directly contains the memory address of the operand.

**Effective Address (EA):** `EA = Address field`

**How it works:** The CPU reads the address field, treats it directly as a memory address, and fetches the operand from that memory location.

**Example instruction:** `MOV R1, [200]` (Load into R1 the value stored at memory address 200)

**Step-by-step:**
1. Instruction contains address field = 200.
2. `EA = 200`.
3. CPU accesses memory location 200 and fetches its content into R1.

**Advantages**
- Simple to understand and implement.
- Only one memory access needed to fetch the operand (after fetching the instruction itself).

**Disadvantages**
- Limited address range — the address field's bit-width limits how much memory can be directly addressed.
- Less flexible for dynamic (runtime-determined) addresses.

**When useful:** Accessing fixed, known memory locations (e.g., global variables at fixed addresses).

---

### 3. Indirect Addressing

**Definition:** The address field of the instruction contains the address of a memory location that itself holds the actual address of the operand (a "pointer to a pointer" style access).

**Effective Address (EA):** `EA = M[Address field]` (i.e., the content found at the address given in the instruction)

**How it works:** The CPU first goes to the memory location given by the address field, reads the value stored there (which is itself another address), and *then* uses that as the actual address of the operand.

**Example instruction:** `MOV R1, @200` (or `MOV R1, [[200]]`)

**Step-by-step:**
1. Instruction contains address field = 200.
2. CPU accesses memory location 200 → suppose it contains the value 500.
3. `EA = 500` (the value found at location 200).
4. CPU accesses memory location 500 and fetches the actual operand into R1.

**Advantages**
- Allows access to a much larger effective address range than the instruction's address field alone would allow.
- Useful for implementing pointers.

**Disadvantages**
- Slower — requires **two** memory accesses to fetch the operand (one to get the pointer, one to get the actual data).

**When useful:** Implementing pointer-based data structures, passing large addresses indirectly.

---

### 4. Register Addressing

**Definition:** The operand is held directly in a CPU register, and the instruction's address field simply names that register (not a memory address).

**Effective Address (EA):** Not applicable in the memory sense — the register itself contains the operand.

**How it works:** The instruction specifies a register number; the CPU reads the operand directly from that register (no memory access at all).

**Example instruction:** `MOV R1, R2` (Copy the content of register R2 into R1)

**Step-by-step:** The CPU directly reads R2's content (already inside the CPU) and writes it into R1 — extremely fast, no bus/memory transaction needed.

**Advantages**
- Fastest possible operand access after immediate addressing — no memory access at all.
- Shorter instructions (register numbers need far fewer bits than full memory addresses).

**Disadvantages**
- Very limited — the number of available registers is small, restricting how much data can be addressed this way at once.

**When useful:** Performing fast operations on values already loaded into registers (very common in loops/arithmetic-heavy code).

---

### 5. Register Indirect Addressing

**Definition:** The instruction's address field names a register that **contains the memory address** of the actual operand (the register acts as a pointer).

**Effective Address (EA):** `EA = Content of the specified register`

**How it works:** The CPU reads the register named in the instruction, treats its content as a memory address, and fetches the operand from that address.

**Example instruction:** `MOV R1, (R2)` (Load into R1 the value at the memory address contained in R2)

**Step-by-step:**
1. Instruction names register R2 as holding a pointer.
2. CPU reads R2's content → suppose it is the address 300.
3. `EA = 300`.
4. CPU fetches the operand from memory location 300 into R1.

**Advantages**
- Requires only **one** memory access to fetch the operand (faster than indirect addressing via memory).
- Very useful for array/pointer traversal — the register can be updated to point to successive elements.

**Disadvantages**
- Requires the address to first be loaded into a register (an extra instruction, in many cases).

**When useful:** Traversing arrays and dynamic data structures where a pointer register is updated across a loop.

---

### 6. Indexed Addressing

**Definition:** The Effective Address is calculated by adding the content of an **index register** to the address field (constant) given in the instruction.

**Effective Address (EA):** `EA = Address field + Content of Index Register`

**How it works:** Commonly used for accessing elements of an array — the address field gives the array's base/start address, and the index register gives the offset (which element).

**Example instruction:** `MOV R1, 200(RX)` (assume address field = 200, index register RX contains 5)

**Step-by-step:**
1. Address field = 200 (base address of array).
2. Index register RX = 5 (the desired element's offset).
3. `EA = 200 + 5 = 205`.
4. CPU fetches the operand from memory location 205 into R1.

**Advantages**
- Very efficient for accessing array elements — simply change the index register to move through the array without changing the instruction itself.

**Disadvantages**
- Requires an extra addition operation to compute the EA (small extra hardware/time cost).

**When useful:** Array processing, iterating through lists of data in loops.

---

### 7. Base Register Addressing

**Definition:** The Effective Address is calculated by adding the address field (offset) to the content of a designated **base register**, which typically holds the starting address of a data segment/block.

**Effective Address (EA):** `EA = Address field + Content of Base Register`

**How it works:** Very similar in *formula* to indexed addressing, but conceptually the base register represents the **start of a memory region/segment**, while the address field represents an offset within that region.

**Example instruction:** `MOV R1, 20(RB)` (assume address field = 20, base register RB contains 1000)

**Step-by-step:**
1. Base register RB = 1000 (start of the data segment).
2. Address field = 20 (offset within the segment).
3. `EA = 1000 + 20 = 1020`.
4. CPU fetches the operand from memory location 1020 into R1.

**Advantages**
- Supports **relocatable code** — if a program/segment is loaded at a different starting memory address, only the base register needs updating; the offsets in instructions stay the same.

**Disadvantages**
- Requires an extra addition to compute EA, plus a dedicated base register must be maintained correctly.

**When useful:** Operating systems and relocatable program loading, where the same program can be placed at different memory locations at different times.

> **Note:** Indexed addressing and base register addressing use the **same underlying formula** (`address field + register content`), but differ in *purpose/interpretation*: indexed addressing typically varies the register to step through array elements, while base addressing typically keeps the register fixed as a segment's start and varies the offset.

---

### 8. Relative Addressing

**Definition:** The Effective Address is calculated by adding the address field (offset) to the current content of the **Program Counter (PC)**.

**Effective Address (EA):** `EA = Address field + Content of PC`

**How it works:** The address field represents a signed offset *relative to* the address of the current (or next) instruction, rather than an absolute address.

**Example instruction:** `JMP +10` (assume PC currently = 500)

**Step-by-step:**
1. PC = 500 (address of the next instruction).
2. Address field (offset) = +10.
3. `EA = 500 + 10 = 510`.
4. Control transfers (jumps) to memory location 510.

**Advantages**
- Enables **position-independent code** — the same jump instruction works correctly regardless of where in memory the program is actually loaded, since the offset is relative, not absolute.
- Commonly and efficiently used for branch/jump instructions.

**Disadvantages**
- Limited range — how far the jump can go depends on the number of bits available for the offset in the address field.

**When useful:** Implementing branch, jump, and loop instructions in a program.

---

### 9. Auto-Increment Addressing

**Definition:** A variant of register indirect addressing where the register (used as a pointer) is **automatically incremented** *after* it is used to access the operand.

**Effective Address (EA):** `EA = Content of Register` (before incrementing)

**How it works:** The operand is first fetched using the register's current value as the address; then the register's content is incremented (typically by the size of the data accessed), ready to point to the *next* element automatically.

**Example instruction:** `MOV R1, (R2)+`

**Step-by-step:**
1. `EA = Content of R2` (say R2 = 300).
2. Fetch operand from memory location 300 into R1.
3. **After** the access, increment R2: `R2 ← R2 + 1` (or `+size of data`).
4. R2 now points to the next element (e.g., 301), ready for the next access.

**Advantages**
- Extremely useful for stepping through arrays/sequential data automatically, without needing a separate "increment" instruction.
- Reduces instruction count in loops.

**Disadvantages**
- Slightly more complex hardware (must support automatic post-access increment).

**When useful:** Sequentially processing array elements or stack-like structures moving in one direction.

---

### 10. Auto-Decrement Addressing

**Definition:** A variant of register indirect addressing where the register (used as a pointer) is **automatically decremented** *before* it is used to access the operand.

**Effective Address (EA):** `EA = Content of Register (after decrementing)`

**How it works:** The register's content is decremented first; the *new* (decremented) value is then used as the address to access the operand.

**Example instruction:** `MOV R1, -(R2)`

**Step-by-step:**
1. **Before** the access, decrement R2: `R2 ← R2 - 1` (say R2 was 300, now becomes 299).
2. `EA = Content of R2` (now 299).
3. Fetch the operand from memory location 299 into R1.

**Advantages**
- Ideal for stack PUSH-style operations (moving downward through memory) and for reverse traversal of arrays.

**Disadvantages**
- Slightly more complex hardware, similar to auto-increment.

**When useful:** Implementing stack operations, or traversing data structures in the reverse direction.

> **Key distinction:** Auto-increment changes the register **after** use; auto-decrement changes the register **before** use.

---

### 11. Implied / Implicit Addressing

**Definition:** The operand's location is **not specified at all** in the instruction — it is implicitly understood/fixed by the definition of the instruction itself (often referring to a specific register like the accumulator, or the top of the stack).

**Effective Address (EA):** Not applicable — no address field is used; the operand location is fixed by the instruction's design.

**How it works:** Certain instructions are hardwired to always operate on a specific, predetermined location.

**Example instruction:** `CLC` (Clear Carry flag — operates implicitly on the status/flag register; no operand needs to be specified) or `PUSH` (implicitly operates on the stack, using the SP)

**Step-by-step:** The CPU decodes the instruction and, because its definition fixes the operand location, directly performs the operation on that fixed location — no address calculation of any kind is needed.

**Advantages**
- Shortest possible instructions — no address bits needed at all for the operand.
- Very fast decoding.

**Disadvantages**
- Not flexible — can only be used for the one specific, predetermined operand/location the instruction was designed for.

**When useful:** Instructions that inherently work on a fixed, well-known location — accumulator-based arithmetic, stack operations, flag manipulation.

---

### Addressing Modes — Comparison Table

| Addressing Mode | Address/EA | Example | Main Idea |
|---|---|---|---|
| Immediate | Operand itself (in the instruction) | `MOV R1, #5` | Operand is a constant, given directly |
| Direct | EA = address field | `MOV R1, [200]` | Address field is the actual memory address |
| Indirect | EA = M[address field] | `MOV R1, @200` | Address field points to a location holding the real address |
| Register | Register contains operand | `MOV R1, R2` | Operand is inside a register, no memory access |
| Register Indirect | EA = content of register | `MOV R1, (R2)` | Register holds the memory address of the operand |
| Indexed | EA = address field + index register | `MOV R1, 200(RX)` | Base address (field) + variable offset (index register) |
| Base Register | EA = address field + base register | `MOV R1, 20(RB)` | Offset (field) + fixed segment start (base register) |
| Relative | EA = address field + PC | `JMP +10` | Offset relative to the current instruction address |
| Auto-Increment | EA = register content (before increment) | `MOV R1, (R2)+` | Use register as address, then increment it |
| Auto-Decrement | EA = register content (after decrement) | `MOV R1, -(R2)` | Decrement register first, then use as address |
| Implied/Implicit | Not applicable (fixed by instruction) | `CLC` | Operand location is built into the instruction's meaning |

### Key Points

- Addressing modes exist to balance **flexibility**, **instruction length**, and **execution speed**.
- Modes that require memory access to determine the EA (like indirect) are slower than those that don't (like immediate or register).
- Indexed and base register addressing use the same formula but serve different typical purposes (array traversal vs. relocation).
- Auto-increment/decrement modes remove the need for separate pointer-update instructions in loops.

### Exam Point

For every addressing mode, be ready to: (1) state its EA formula, (2) give one example instruction, and (3) state one advantage and one disadvantage. This is the single most numerically/conceptually tested topic in this unit.

---

## Important Comparisons

### CPU vs Processor

| Aspect | CPU | Processor |
|---|---|---|
| Meaning | The core unit (ALU + CU + Registers) that executes instructions | A broader/general term, often used interchangeably with CPU; can also refer to specialized processing chips (e.g., GPU, DSP) |
| Usage | Standard term in computer organization | Commonly used in everyday and marketing language |
| Scope | Refers specifically to the central unit inside a computer | Can refer to any device that "processes" data, not just the central one |

### Register vs Memory

*(See the detailed table already provided in the [Registers](#registers) section — repeated below for quick comparison access.)*

| Aspect | Register | Memory |
|---|---|---|
| Location | Inside CPU | Outside CPU (RAM) |
| Speed | Very fast | Slower |
| Size | Very small | Large |
| Access | By name/number, very few | Via address bus, many locations |

### Data Bus vs Address Bus vs Control Bus

*(Repeated from the [Types of Buses](#types-of-buses) section.)*

| Bus | Purpose | Direction |
|---|---|---|
| Data Bus | Carries actual data | Bidirectional |
| Address Bus | Carries the address to access | Unidirectional (CPU → Memory/I/O) |
| Control Bus | Carries control/timing signals | Mixed |

### Single Bus vs Multiple Bus

*(Repeated from [Bus Architecture](#bus-architecture).)*

| Aspect | Single Bus | Multiple Bus |
|---|---|---|
| Simultaneous transfers | No | Yes |
| Cost | Lower | Higher |
| Performance | Lower | Higher |

### Centralized vs Distributed Arbitration

*(Repeated from [Bus Arbitration](#bus-arbitration).)*

| Aspect | Centralized | Distributed |
|---|---|---|
| Decision maker | One arbiter | All devices together |
| Failure point | Single point of failure | No single point of failure |

### Push vs Pop

*(Repeated from [Stack Organization](#stack-organization).)*

| Aspect | PUSH | POP |
|---|---|---|
| Action | Adds element to top | Removes element from top |
| SP effect | Incremented | Decremented |

### Register vs Register Indirect Addressing

| Aspect | Register Addressing | Register Indirect Addressing |
|---|---|---|
| What register holds | The operand itself | The **address** of the operand |
| Memory access needed | None | One memory access |
| Speed | Fastest | Slightly slower (one memory access) |
| Example | `MOV R1, R2` | `MOV R1, (R2)` |

### Direct vs Indirect Addressing

| Aspect | Direct Addressing | Indirect Addressing |
|---|---|---|
| EA | EA = address field | EA = M[address field] |
| Memory accesses to fetch operand | One | Two |
| Speed | Faster | Slower |
| Addressable range | Limited by address field size | Can be larger (since the stored pointer can hold a bigger address) |

### Immediate vs Direct Addressing

| Aspect | Immediate Addressing | Direct Addressing |
|---|---|---|
| Operand location | Inside the instruction itself | In memory, at the address given by the address field |
| Memory access needed | None | One |
| Use case | Fixed constants | Variables at known fixed memory addresses |

---

## Numerical / Conceptual Examples

### Example 1: Address Bus and Addressable Memory

**Given:** Address Bus = 16 bits

**Concept:** The number of unique addresses that can be represented by `n` bits is $2^n$, because each bit can independently be 0 or 1, giving $2 \times 2 \times \dots$ ($n$ times) total combinations.

**Calculation:**

$$
\text{Number of addressable locations} = 2^{16} = 65{,}536 \text{ locations}
$$

**Conclusion:** A processor with a 16-bit address bus can access a maximum of 65,536 (64K) distinct memory locations.

### Example 2: Address Bus with 20 bits

**Given:** Address Bus = 20 bits

**Calculation:**

$$
2^{20} = 1{,}048{,}576 \text{ locations} \; (\text{1 MB, if each location = 1 byte})
$$

### Example 3: Bus Bandwidth

**Given:** Data bus width = 4 bytes (32 bits), Bus speed = 100 million transfers/second

**Calculation:**

$$
\text{Bandwidth} = 4 \text{ bytes} \times 100{,}000{,}000 = 400{,}000{,}000 \text{ bytes/sec} = 400 \text{ MB/s}
$$

### Example 4: Effective Address — Indexed Addressing

**Given:** Address field = 300, Index register content = 15

**Calculation:**

$$
EA = 300 + 15 = 315
$$

**Conclusion:** The CPU will access memory location 315 to fetch the operand.

### Example 5: Effective Address — Indirect Addressing

**Given:** Address field = 100. Memory location 100 contains the value 450.

**Calculation:**

$$
EA = M[100] = 450
$$

**Conclusion:** The CPU accesses memory location 450 (not 100) to get the actual operand — two memory accesses were required in total.

### Example 6: Stack Trace

**Given:** Initial stack is empty, SP = 0 (points below the first slot).

**Operations:** `PUSH 10`, `PUSH 20`, `PUSH 30`, `POP`, `PUSH 40`

| Step | Operation | Stack (bottom → top) | SP points to (top value) |
|---|---|---|---|
| 1 | PUSH 10 | [10] | 10 |
| 2 | PUSH 20 | [10, 20] | 20 |
| 3 | PUSH 30 | [10, 20, 30] | 30 |
| 4 | POP (removes 30) | [10, 20] | 20 |
| 5 | PUSH 40 | [10, 20, 40] | 40 |

**Conclusion:** After these operations, the stack top holds 40, and the value 30 was returned by the POP operation.

---

## Exam-Oriented Section

### Very Short Answer Questions

1. What is a digital computer?
2. Name the five functional units of a computer.
3. What is the difference between Computer Architecture and Computer Organization?
4. What is a bus?
5. Define bus width.
6. What is bus bandwidth?
7. What is the formula for bus bandwidth?
8. What is single bus architecture?
9. What is multiple bus architecture?
10. Name the three types of buses.
11. What is the direction of the address bus?
12. What is bus arbitration?
13. Define bus master.
14. What is daisy chain arbitration?
15. What is distributed arbitration?
16. What is a register?
17. What does MAR stand for?
18. What does MDR stand for?
19. What is the LIFO principle?
20. What is Effective Address (EA)?

**Sample Answers (a few key ones):**

- **What is a bus?** A bus is a set of parallel wires that provides a common communication pathway between components of a computer, carrying data, addresses, or control signals.
- **Define bus master.** The bus master is the device that currently has control of the bus and can initiate a data transfer on it.
- **What does MAR stand for?** Memory Address Register — it holds the address of the memory location to be accessed.
- **What is Effective Address (EA)?** The actual memory address, calculated according to the rules of a given addressing mode, that is ultimately used to access the operand.

### Short Answer Questions

1. Explain the functional units of a computer with a diagram.
2. Explain the difference between data bus, address bus, and control bus.
3. Explain single bus vs multiple bus architecture.
4. Explain daisy chain arbitration with its advantages and disadvantages.
5. Explain centralized parallel arbitration.
6. What is a common bus system? How does it work?
7. Explain the memory read operation step-by-step.
8. Explain the memory write operation step-by-step.
9. Explain Register Transfer Language with an example.
10. What is a stack? Explain PUSH and POP operations.
11. Explain register indirect addressing with an example.
12. Explain indexed addressing with an example.
13. Differentiate between direct and indirect addressing.
14. What is auto-increment addressing? Give an example.
15. Explain the role of the Stack Pointer.

### Long Answer Questions

1. Explain, with a labeled diagram, the functional units of a digital computer and how they interact.
2. Explain bus architecture in detail — cover single bus, multiple bus, and common bus systems, with diagrams.
3. Explain bus arbitration in detail. Cover centralized (daisy chain and parallel) and distributed arbitration, with diagrams, advantages, and disadvantages.
4. Explain memory read and memory write operations in detail, using RTL notation and diagrams.
5. Explain general register organization with a diagram, and trace through the operation `R1 ← R2 + R3` step-by-step.
6. Explain stack organization in detail — cover LIFO, PUSH, POP, register stack vs memory stack, and applications.
7. Explain any five addressing modes in detail, giving EA formulas, examples, advantages, and disadvantages for each.
8. Explain processor organization — how do the ALU, registers, control unit, and internal buses work together to execute an instruction?
9. Explain the difference between Computer Architecture and Computer Organization with suitable examples.
10. Explain the concept of registers in detail — cover PC, IR, MAR, MDR, Accumulator, GPRs, SP, and Flag register.

### Difference-Based Questions

1. Differentiate between Computer Architecture and Computer Organization.
2. Differentiate between single bus and multiple bus architecture.
3. Differentiate between data bus, address bus, and control bus.
4. Differentiate between centralized and distributed bus arbitration.
5. Differentiate between register and memory.
6. Differentiate between PUSH and POP operations.
7. Differentiate between direct and indirect addressing.
8. Differentiate between immediate and direct addressing.
9. Differentiate between register addressing and register indirect addressing.
10. Differentiate between indexed addressing and base register addressing.

### Numerical / Problem-Based Questions

1. If the address bus of a processor is 24 bits wide, how many memory locations can it address? *(Answer: $2^{24} = 16{,}777{,}216$ locations, i.e., 16 MB.)*
2. A bus has a width of 8 bytes and operates at 200 million transfers per second. Calculate its bandwidth. *(Answer: $8 \times 200{,}000{,}000 = 1{,}600{,}000{,}000$ bytes/sec = 1.6 GB/s.)*
3. In indexed addressing, if the address field is 500 and the index register contains 25, what is the Effective Address? *(Answer: $EA = 500 + 25 = 525$.)*
4. In indirect addressing, if the address field is 150 and memory location 150 contains the value 600, what is the Effective Address? *(Answer: $EA = M[150] = 600$.)*
5. Trace the stack contents and SP after the operations: `PUSH 5`, `PUSH 15`, `POP`, `PUSH 25`. *(Answer: Final stack = [5, 25], top = 25; the POP returned 15.)*
6. If a processor has a 12-bit address bus, what is the maximum memory size it can address (assuming byte-addressable memory)? *(Answer: $2^{12} = 4096$ bytes = 4 KB.)*

---

## Quick Revision

### Important Definitions (One-Line)

- **Bus:** Shared communication pathway for data/address/control signals.
- **Bus Arbitration:** Process of deciding which device gets control of the bus.
- **Register:** Small, fast storage inside the CPU.
- **RTL:** Symbolic notation describing register-level data transfers.
- **Stack:** LIFO data structure using PUSH/POP.
- **Addressing Mode:** Rule for determining the Effective Address of an operand.
- **Effective Address (EA):** The actual address used to access the operand, computed per the addressing mode.

### Important Formulas

| Formula | Meaning |
|---|---|
| $2^n$ | Number of addressable locations for an n-bit address bus |
| Bandwidth = Bus Width × Bus Speed | Maximum data transfer rate of a bus |
| EA (Direct) = Address field | — |
| EA (Indirect) = M[Address field] | — |
| EA (Register Indirect) = Content of Register | — |
| EA (Indexed) = Address field + Index Register | — |
| EA (Base Register) = Address field + Base Register | — |
| EA (Relative) = Address field + PC | — |

### Important Diagrams to Remember

- Functional units block diagram (Input → CPU (ALU+CU+Regs) ↔ Memory → Output).
- CPU – Bus – Memory/I/O basic connection diagram.
- Daisy chain vs parallel arbitration diagrams.
- Memory read/write step diagrams (MAR/MDR flow).
- Common bus system with multiplexers for general register organization.
- Stack diagram showing Top/Bottom with PUSH/POP.

### Important Differences (Quick List)

- Architecture (what) vs Organization (how).
- Data Bus (data) vs Address Bus (location) vs Control Bus (operation/timing).
- Single Bus (one path, bottleneck) vs Multiple Bus (parallel paths, faster).
- Centralized (one arbiter) vs Distributed (all devices decide) arbitration.
- Register (fast, inside CPU) vs Memory (large, outside CPU).
- PUSH (add, SP++) vs POP (remove, SP--).
- Direct (EA = field) vs Indirect (EA = M[field]) addressing.

### Important Terms

CPU, ALU, CU, Register, Bus, Bus Master, Bus Arbitration, RTL, Micro-operation, MAR, MDR, PC, IR, SP, Stack, Effective Address, Addressing Mode.

### Addressing Mode Formulas (Recap Table)

| Mode | EA Formula |
|---|---|
| Immediate | Operand is in the instruction |
| Direct | EA = Address field |
| Indirect | EA = M[Address field] |
| Register | Operand is in the register |
| Register Indirect | EA = Register content |
| Indexed | EA = Address field + Index Register |
| Base Register | EA = Address field + Base Register |
| Relative | EA = Address field + PC |
| Auto-Increment | EA = Register content, then Register++ |
| Auto-Decrement | Register--, then EA = Register content |
| Implied | No address needed |

### Bus Concepts Recap

- Bus = shared communication path.
- Types: Data (bidirectional), Address (unidirectional), Control (mixed).
- Architecture: Single bus (simple, bottleneck) vs Multiple bus (complex, faster).
- Arbitration: Centralized (daisy chain / parallel) vs Distributed.

### Stack Operations Recap

```text
PUSH:  SP ← SP + 1 ;  M[SP] ← DATA
POP:   DATA ← M[SP] ;  SP ← SP - 1
```

### Register Transfer Notation Recap

```text
R2 ← R1          (copy R1 into R2)
R3 ← R1 + R2      (add R1 and R2, store in R3)
MAR ← Address     (load address into MAR)
MDR ← M[MAR]      (memory read into MDR)
M[MAR] ← MDR      (memory write from MDR)
```

---

## Glossary

| Term | Definition |
|---|---|
| **CPU** | Central Processing Unit — the "brain" of the computer that executes instructions |
| **ALU** | Arithmetic Logic Unit — performs arithmetic and logic operations |
| **CU** | Control Unit — generates control signals to coordinate operations |
| **Register** | Small, high-speed storage inside the CPU |
| **Bus** | A shared set of wires used to transfer data/address/control signals |
| **Data Bus** | Bus lines carrying actual data |
| **Address Bus** | Bus lines carrying the memory/I/O address to be accessed |
| **Control Bus** | Bus lines carrying control/timing signals |
| **Bus Master** | The device currently in control of, and driving, the bus |
| **Bus Arbitration** | The process of deciding which device gets control of the bus |
| **RTL** | Register Transfer Language — notation for describing register-level data movement |
| **Micro-operation** | An elementary hardware operation performed in a single clock cycle |
| **MAR** | Memory Address Register — holds the address to be accessed in memory |
| **MDR** | Memory Data/Buffer Register — holds data being transferred to/from memory |
| **PC** | Program Counter — holds the address of the next instruction to fetch |
| **IR** | Instruction Register — holds the instruction currently being executed |
| **SP** | Stack Pointer — holds the address of the top of the stack |
| **Stack** | A LIFO data structure supporting PUSH and POP operations |
| **Effective Address** | The actual address used to access an operand, as computed by an addressing mode |
| **Addressing Mode** | The rule that determines how an instruction's operand/address is interpreted |

---

## Common Mistakes Students Make

- **Confusing address bus with data bus** — Remember: the address bus says *where*, the data bus carries *what*. The address bus is unidirectional; the data bus is bidirectional.
- **Confusing MAR and MDR** — MAR always holds an *address*; MDR always holds *data*. If you remember "A for Address" in MAR, you won't mix them up.
- **Confusing direct and indirect addressing** — In direct addressing, the address field *is* the address of the operand. In indirect addressing, the address field points to a location that *itself contains* the address of the operand (one extra memory access).
- **Confusing register and memory** — Registers are inside the CPU, extremely fast, but very few in number. Memory is outside the CPU, slower, but has a huge capacity.
- **Confusing PUSH and POP** — PUSH *adds* to the top of the stack and typically increments SP; POP *removes* from the top and typically decrements SP. Always relate the operation name to whether data is going *in* or coming *out*.
- **Thinking that a bus is only a physical wire** — A bus is better understood as a *shared communication concept* (a group of lines used according to protocols/timing/arbitration rules), not just "some wires." The arbitration, timing, and control aspects are equally important.
- **Confusing bus arbitration with bus architecture** — Bus architecture is about *how many buses exist and how they're arranged* (single/multiple). Bus arbitration is about *deciding who gets to use a (shared) bus* when there's contention. These are related but distinct topics.
- **Mixing up indexed and base register addressing** — Both use the same formula (`address field + register`), but conceptually indexed addressing is meant for varying an offset (like array traversal), while base addressing is meant for a fixed segment start with a varying offset field. Don't assume they're identical in *purpose* just because the formula looks the same.
- **Forgetting the "before vs after" rule in auto-increment/decrement** — Auto-increment: use register, *then* increment. Auto-decrement: decrement register, *then* use it. Mixing this order up is a very common exam mistake.

---

## What You Should Know After Completing This Unit

- [ ] I can explain functional units of a computer.
- [ ] I can explain bus architecture.
- [ ] I can differentiate data, address and control buses.
- [ ] I can explain bus arbitration.
- [ ] I can explain register transfer.
- [ ] I can explain memory read/write.
- [ ] I can explain processor organization.
- [ ] I can explain stack organization.
- [ ] I can calculate effective addresses.
- [ ] I can explain different addressing modes.

---

## 📚 Study Tip

Understand the concept first, then memorize definitions and formulas.

---

## ⭐ Author

Notes prepared for BMC105: Computer Organization & Architecture.

---