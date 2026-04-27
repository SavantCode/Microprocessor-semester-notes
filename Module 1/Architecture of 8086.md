# Architecture of 8086: 
https://www.geeksforgeeks.org/computer-organization-architecture/architecture-of-8086/

![alt text](image-1.png)
![alt text](image.png)


The 8086 architecture is divided into two independent functional units: the **Bus Interface Unit (BIU)** and the **Execution Unit (EU)**. This division is the key to **Pipelining**, which allows fetching and executing to happen simultaneously.


### 1. Bus Interface Unit (BIU)
The BIU handles all external transfers of data and addresses on the system bus. Its primary job is to get instructions ready for the EU.

* **Instruction Queue (6-Byte):** A FIFO (First-In-First-Out) buffer that stores up to 6 bytes of instruction code. This enables **Pipelining**—fetching next instructions while the current one is being executed.
* **Segment Registers (16-bit):**
    * **CS (Code Segment):** Stores the base address of the program code.
    * **DS (Data Segment):** Points to the base address of data.
    * **SS (Stack Segment):** Manages the stack area for temporary storage.
    * **ES (Extra Segment):** Used primarily for string operations.
* **Instruction Pointer (IP):** Holds the **offset address** of the next instruction.
* **Address Generation Circuit:** Calculates the **20-bit Physical Address** using the formula:  
    `Physical Address = Segment Address × 10H + Offset Address`.

---

### 2. Execution Unit (EU)
The EU decodes and executes the instructions received from the BIU queue. It does not connect directly to the system bus.

* **Control Unit:** The "brain" within the EU; it decodes instructions and generates internal timing/control signals.
* **Arithmetic Logic Unit (ALU):** Performs 16-bit arithmetic (ADD, SUB, MUL, DIV) and logical (AND, OR, XOR) operations.
* **General Purpose Registers:**
Each of these is **16-bit**, but they can be split into two **8-bit** registers (High and Low) for backward compatibility with 8-bit code (like the 8085 or 8051).

    * **AX (Accumulator):** Preferred for arithmetic, logic, and I/O operations.
    * **BX (Base):** Used for indirect memory addressing.
    * **CX (Count):** Automatically used as a counter in loops and string operations.
    * **DX (Data):** Used for I/O port addressing and multiplication/division.
* **Pointer and Index Registers:**
    * **SP (Stack Pointer):** Offset for the Stack Segment.
    * **BP (Base Pointer):** Accesses data within the stack.
    * **SI/DI (Source/Destination Index):** Used for indexed addressing and string manipulation.
* **Flag Register (16-bit):** Contains 9 active flags (6 **Status Flags** like Carry, Zero, Sign, and 3 **Control Flags** like Interrupt, Direction).


| Flag Type | Key Flags for Exams |
| :--- | :--- |
| **Status Flags** | **Carry (CF):** Out-of-bounds math. **Zero (ZF):** Result was 0. **Sign (SF):** Result was negative. |
| **Control Flags** | **Direction (DF):** If 1, string tasks go backward; if 0, they go forward. **Interrupt (IF):** If 0, the CPU ignores external hardware interrupts. |


---


---

### 1. The Control Unit (The Orchestrator)
While the BIU brings the "raw" code, the Control Unit is what translates it.
* **Instruction Decoder:** It pulls the opcode from the **6-byte queue**. It identifies what the operation is (e.g., is this an "ADD" or a "MOV"?).
* **Timing Signals:** It synchronizes the internal steps. For example, it tells the ALU when to start a calculation and tells a register when to "open" its gates to receive the result.



### 2. General Purpose Registers (The Workhorses)
Each of these is **16-bit**, but they can be split into two **8-bit** registers (High and Low) for backward compatibility with 8-bit code (like the 8085 or 8051).

* **AX (Accumulator):**
    * **Exam Point:** It is mandatory for certain instructions like **MUL (Multiply)** and **DIV (Divide)**.
    * **I/O Operations:** Data entering or leaving the CPU via the `IN` or `OUT` instructions must pass through AX.
* **BX (Base Register):**
    * **Functionality:** It is the only general-purpose register that can be used as a **pointer**. It holds the offset address of data located in the Data Segment.
* **CX (Count Register):**
    * **Functionality:** Essential for the `LOOP` instruction. Every time a loop runs, the CPU automatically decrements CX. When CX hits zero, the loop ends.
* **DX (Data Register):**
    * **Functionality:** In 32-bit multiplication ($16 \times 16$), the high 16 bits of the result are stored in DX, and the low 16 bits in AX.

### 3. Pointer and Index Registers (The Address Builders)
Unlike general registers, these **cannot** be split into 8-bit halves.

* **SP (Stack Pointer):** Always points to the **current top** of the stack. It works with the **SS (Stack Segment)** register.
* **BP (Base Pointer):** Used by programmers to access data stored deep inside the stack without moving the Stack Pointer.
* **SI (Source Index) & DI (Destination Index):** * In **String Operations** (like copying a block of memory), SI points to the source data and DI points to the destination.



### 4. Arithmetic Logic Unit (ALU)
The ALU is 16 bits wide. It takes two operands (usually one from the Accumulator and one from another register or memory) and processes them.
* It updates the **Flag Register** immediately after every operation. This is crucial because the next instruction (like a Jump) usually depends on those flags.

### 5. Flag Register (The Status Report)
This 16-bit register acts as a "scoreboard" for the ALU. 



| Flag Type | Key Flags for Exams |
| :--- | :--- |
| **Status Flags** | **Carry (CF):** Out-of-bounds math. **Zero (ZF):** Result was 0. **Sign (SF):** Result was negative. |
| **Control Flags** | **Direction (DF):** If 1, string tasks go backward; if 0, they go forward. **Interrupt (IF):** If 0, the CPU ignores external hardware interrupts. |

---

**Summary for Memory:**
Think of the **EU** as a chef in a kitchen. The **BIU** is the delivery driver bringing ingredients (instructions/data). The **General Registers** are the bowls holding ingredients, the **ALU** is the stove where the cooking happens, and the **Flags** are the timers/sensors that tell the chef if the food is ready or burnt.