# Intel 8086 – Key Points

- The Intel 8086 microprocessor is a 16-bit HMOS microprocessor.
- It is available in a 40-pin Dual Inline Package (DIP).
- It operates on a 5V DC power supply.
- It has a 20-line address bus.
- It has a 16-line data bus.
- The address bus lines are multiplexed to reduce pin count:
  - Lower 16 address lines (A0–A15) are multiplexed with data lines (D0–D15).
  - Higher 4 address lines (A16–A19) are multiplexed with status signals.


![alt text](image-3.png)

# AD0–AD15: Address/Data Bus (8086)

- AD0–AD15 are **multiplexed lines** used for both **address and data**.
- They represent the **lower-order address bus (A0–A15)**.
- Multiplexing is used to **reduce the number of pins**.

## Working

- **During address transmission:**
  - These lines carry address.
  - Denoted as **A0–A15**.

- **During data transmission:**
  - These lines carry data.
  - Denoted as:
    - **D0–D7** (lower byte)
    - **D8–D15** (upper byte)
    - or **D0–D15** (full 16-bit data)

- Same physical lines → **Address at one time, Data at another time**

---
# A16–A19: High-Order Address Bus (8086)

- A16–A19 are the **higher-order address lines** of the 8086 microprocessor.
- They are **multiplexed with status signals** to reduce pin count.

## Working

- **During address transmission:**
  - These lines carry the **higher 4 bits of the 20-bit address**.
  - Denoted as **A16–A19**.

- **During other times:**
  - These lines carry **status signals**.
  - Indicate the **current operation/status of the processor**.

- Same lines → **Address (higher bits) or Status signals**, depending on operation phase

---

# S2, S1, S0: Status Pins (8086)

- S2, S1, S0 are **status pins** that indicate the **type of operation**.
- They are used by the **8288 bus controller** to generate control signals.
- Active during **T1, T2, T4** states.
- Passive state = **(1,1,1)** during T3 or wait state.
- Change in these signals indicates **start of a new bus cycle**.

# A16/S3 – A19/S6 (Multiplexed Address/Status Lines)

- A16/S3, A17/S4, A18/S5, A19/S6 are **multiplexed lines**.
- They carry **higher-order address (A16–A19)** during address phase.
- They carry **status signals (S3–S6)** during other times.
- Multiplexing is used to **reduce pin count**.

- Same lines → **Address (A16–A19)** or **Status (S3–S6)** depending on time.

---
# BHE’/S7: Bus High Enable / Status (8086)

- BHE’ (Bus High Enable) is an **active-low signal**.
- During **T1**, BHE’ = 0 enables the **upper data bus (D8–D15)**.
- Used when **8-bit devices are connected to upper byte** of data bus.
- It is **multiplexed with status signal S7**.

## Working
- **T1:** Works as **BHE’** (selects upper byte).
- **T2, T3, T4:** Works as **status signal S7**.

- BHE’ → selects **upper 8 bits (D8–D15)**  
- Same pin → used as **S7 status signal** later

---
# RD’ (Read Signal)

- RD’ is a **control signal** of the 8086 microprocessor.
- It is an **output signal**.
- It is **active low** (works when RD’ = 0).

## Function
- Used to **read data from memory or I/O device**.
- When RD’ = 0, the selected device places data on the data bus.

- RD’ LOW → **Read operation is active**

---
# READY Signal (8086)

- READY is an **input signal** to the microprocessor.
- It is used to indicate whether the memory or I/O device is ready for data transfer.
- It is **active high (1)**.

## Function
- If READY = 1 → device is ready, CPU continues operation.
- If READY = 0 → device is slow, CPU enters **wait state (Tw)**.

## Synchronization
- The READY signal from external devices is synchronized using the **Intel 8284A clock generator** before sending it to the microprocessor.

- READY = 1 → Continue operation  
- READY = 0 → CPU waits

---

# INTR: Interrupt Request (8086)

- INTR is a **maskable interrupt request input signal**.
- It is **triggered externally** by I/O devices.
- It is **active high (1)**.

## Function
- CPU checks INTR during the **last clock cycle of each instruction**.
- If INTR = 1 and interrupt is enabled, CPU enters **interrupt acknowledge cycle**.
- Interrupt can be **disabled using Interrupt Flag (IF)**.

## Key Point
- INTR = 1 → Interrupt request is sent  
- CPU responds only if interrupts are enabled

---
# NMI: Non-Maskable Interrupt (8086)

- NMI is a **non-maskable interrupt input signal**.
- It is **edge-triggered** (0 → 1 transition).

## Function
- It generates a **Type 2 interrupt** automatically.
- CPU jumps to an **interrupt service routine (ISR)** using the interrupt vector table in memory.

## Important Points
- It **cannot be disabled (not affected by interrupt flag)**.
- It is triggered at the **end of the current instruction**.
- Internally **synchronized before processing**.

## Key Point
- NMI = **high-priority interrupt that cannot be ignored**

---

# INTA: Interrupt Acknowledge (8086)

- INTA is an **output control signal**.
- It is **active low (0)**.

## Function
- Sent by the CPU to **acknowledge an interrupt request (INTR)**.
- Indicates that the CPU has accepted the interrupt.

## Timing
- Active during **T2, T3, and Tw states** of the interrupt acknowledge cycle.

## Key Point
- INTA = 0 → CPU is **acknowledging the interrupt**

---
# MN/MX’ (Minimum / Maximum Mode)

- MN/MX’ is a **mode selection input pin** of the 8086 microprocessor.
- It decides the **operating mode of the processor**.

## Function
- If MN/MX’ = 1 → **Minimum mode** (single processor system)
- If MN/MX’ = 0 → **Maximum mode** (multiprocessor system)

## Key Point
- This pin defines whether 8086 works as a **simple system (min mode)** or **advanced system with coprocessors (max mode)**.
---
# RQ’/GT1’, RQ’/GT0’: Request/Grant Pins (8086)

- These are **bidirectional bus control signals**.
- Used in **maximum mode** operation.

## Function
- Used by another bus master to **request the CPU to release the bus**.
- CPU responds by **granting control of the bus** after completing the current cycle.

## Priority
- **RQ’/GT0’ has higher priority** than RQ’/GT1’.

## Key Point
- These signals manage **bus sharing between multiple devices (bus arbitration)**.

# TEST’ (Test Input)

- TEST’ is an **input signal** used with the **WAIT instruction**.
- It is checked by the CPU during execution.

## Function
- If TEST’ = 0 → CPU **continues execution**
- If TEST’ = 1 → CPU enters **idle (WAIT state)**

## Key Point
- Used for **synchronization with external devices**.

---

# CLK (Clock Input)

- CLK is the **clock input signal** of the microprocessor.
- It provides the **basic timing reference** for all operations.

## Function
- Controls the **speed of instruction execution**
- Coordinates **internal processing and bus operations**

## Signal Nature
- It is an **asymmetric square wave**
- Has a **33% duty cycle**

## Key Point
- CLK = **heartbeat of the CPU*
---
# RESET (8086)

- RESET is an **input signal**.
- It forces the microprocessor to **stop current execution immediately** and restart.

## Function
- CPU clears internal registers and starts execution from the beginning.
- Must be **active high (1)** for at least **4 clock cycles**.

## Key Point
- RESET = 1 → CPU restarts

---

# Vcc

- Vcc is the **power supply pin**.
- Provides **+5V DC** to the microprocessor.

---

# GND

- GND is the **ground reference pin**.
- It completes the electrical circuit.

---

# QS1, QS0 (Queue Status)

- QS1 and QS0 are **output signals**.
- They indicate the **status of the instruction queue**.

## Key Point
- Used to show **what stage the instruction queue is in (fetch/empty/normal operation)**.
---
# M/IO’ (Memory / I/O)

- Used to distinguish **memory operation or I/O operation**.
- When M/IO’ = 1 → **Memory operation**
- When M/IO’ = 0 → **I/O operation**

---

# DT/R (Data Transmit/Receive)

- Controls the **direction of data transfer** in a system using a data bus transceiver.
- Used with devices like **8286/8287 transceivers**.
- DT/R = 1 → **Transmit (CPU → bus)**
- DT/R = 0 → **Receive (bus → CPU)**

---

# DEN (Data Enable)

- DEN is an **output control signal**.
- It enables the data transceivers in the system : DEN signal “turns ON” the data buffer chips so data can move on the bus

## Function
- Active low (0)
- Activated during:
  - Memory operations
  - I/O operations
  - INTA cycles

---

# HOLD / HLDA (Bus Request and Acknowledge)

## HOLD
- Input signal (active high)
- Indicates another device is requesting control of the **system bus**

## HLDA (Hold Acknowledge)
- Output signal from CPU
- CPU sends HLDA to confirm **bus is released**

## Key Point
- HOLD = request bus  
- HLDA = CPU grants bus control

---
# ALE: Address Latch Enable (8086)

- ALE is a control signal used to **separate address and data** on multiplexed lines.
- It is used to latch the address into external latch ICs like **8282 / 8283**.

## Function
- During **T1 state of a bus cycle**, ALE generates a **high pulse (1)**.
- This pulse stores (latches) the address in the external latch so it remains stable even when the lines later carry data.

## Key Points
- ALE is **active high pulse**.
- It occurs only during **T1 phase**.
- It is **never in floating state** (always has a defined value).
- Helps in **demultiplexing address and data bus**.

## Simple Meaning
👉 ALE = Signal that “locks the address” so it is not lost when data starts flowing.