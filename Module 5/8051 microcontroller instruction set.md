To master the 8051, you have to view its instruction set as a toolkit divided by function. The 8051 has 111 instructions in total, and they are typically grouped into five functional categories.

---
![alt text](image-3.png)


## 1. Data Transfer Instructions
These instructions move data between registers, internal RAM, external RAM, and Program Memory. They do not affect the flags in the Program Status Word (PSW) unless they specifically modify the Accumulator.

* **`MOV`**: Moves data within internal RAM and registers.
* **`MOVX`**: (Move External) Used to access external Data Memory (RAM).
* **`MOVC`**: (Move Code) Used to access Program Memory (ROM), typically for lookup tables.
* **`PUSH` / `POP`**: Used for Stack operations.
* **`XCH`**: Exchanges the contents of the Accumulator with a register or memory location.



---

## 2. Arithmetic Instructions
These instructions perform basic mathematical operations. Unlike many simple controllers, the 8051 includes hardware support for multiplication and division.

* **`ADD` / `ADDC`**: Addition and Addition with Carry.
* **`SUBB`**: Subtract with Borrow. (Note: There is no "SUB" without borrow in 8051).
* **`MUL AB`**: Multiplies $A$ and $B$. The 16-bit result is stored across both registers.
* **`DIV AB`**: Divides $A$ by $B$. Quotient goes to $A$, remainder to $B$.
* **`INC` / `DEC`**: Increment or decrement a value by 1.
* **`DA A`**: Decimal Adjust Accumulator (used after BCD addition).

---

## 3. Logical Instructions
These perform bitwise operations and rotations. They are essential for masking bits or shifting data.

* **`ANL` / `ORL` / `XRL`**: Bitwise AND, OR, and Exclusive OR.
* **`CLR A`**: Clears the Accumulator (sets it to 0).
* **`CPL A`**: Complements the Accumulator (1s complement).
* **`RL` / `RR`**: Rotate Accumulator Left or Right.
* **`RLC` / `RRC`**: Rotate Accumulator Left/Right through the Carry flag.
* **`SWAP`**: Swaps the high and low nibbles (4 bits) of the Accumulator.

---

## 4. Boolean (Bit-Level) Instructions
The 8051 is famous for its **Boolean Processor**. It can manipulate individual bits within specific RAM areas and SFRs.

* **`SETB bit`**: Sets a specific bit to 1.
* **`CLR bit`**: Clears a specific bit to 0.
* **`CPL bit`**: Complements a specific bit.
* **`JB` / `JNB`**: Jump if Bit is set / Jump if Bit is Not set.
* **`JBC`**: Jump if bit is set and then Clear that bit.



---

## 5. Program Branching Instructions
These control the flow of the program, including jumps, calls, and returns.

* **`AJMP` / `LJMP` / `SJMP`**: Absolute, Long, and Short Jumps (differing by memory range).
* **`ACALL` / `LCALL`**: Used to call subroutines.
* **`RET`**: Return from a subroutine.
* **`RETI`**: Return from an Interrupt Service Routine (ISR).
* **`JZ` / `JNZ`**: Jump if Accumulator is Zero / Not Zero.
* **`CJNE`**: (Compare and Jump if Not Equal) Extremely useful for loops and conditional checks.
* **`DJNZ`**: (Decrement and Jump if Not Zero) The standard "for-loop" instruction.

---

### Comparison of Jump Instructions

| Instruction | Range | Description |
| :--- | :--- | :--- |
| **SJMP** | -128 to +127 bytes | Short Jump; relative to current PC |
| **AJMP** | 2 KB | Absolute Jump within the same page |
| **LJMP** | 64 KB | Long Jump to any address in memory |

Since you're preparing for exams, would you like to see how a specific instruction like `CJNE` or `DJNZ` is used in a code snippet to solve a common problem?