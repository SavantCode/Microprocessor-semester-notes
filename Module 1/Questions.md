![alt text](image-10.png)

To solve this for your university exam, we will use the standard 8086 segmentation formula. For any addressing mode, the **Physical Address (PA)** is calculated by shifting the **Segment Address** left by 4 bits (or multiplying by $10H$) and adding the **Effective Address (EA)**.

### **Given Data:**
* **Base Register (BX):** $0158H$
* **Index Register (DI):** $10A5H$
* **Segment Register (DS):** $2100H$
* **Displacement (Disp):** $1B57H$

---

### **General Formula:**
1.  **Effective Address (EA):** The offset within the segment (depends on the addressing mode).
2.  **Physical Address (PA):** $DS \times 10H + EA$

---

### **1. Register Indirect Addressing Mode**
In this mode, the EA is simply the content of the register (usually BX, SI, or DI).
* **EA:** $[BX] = 0158H$
* **PA Calculation:**
    $$PA = (2100H \times 10H) + 0158H$$
    $$PA = 21000H + 0158H = 21158H$$
* **Result:** **EA = $0158H$**, **PA = $21158H$**

---

### **2. Based Addressing Mode**
In this mode, the EA is the sum of a base register and a displacement.
* **EA:** $[BX] + Displacement$
    $$EA = 0158H + 1B57H = 1CAFH$$
* **PA Calculation:**
    $$PA = (2100H \times 10H) + 1CAFH$$
    $$PA = 21000H + 1CAFH = 22CAFH$$
* **Result:** **EA = $1CAFH$**, **PA = $22CAFH$**

---

### **3. Indexed Addressing Mode**
In this mode, the EA is the sum of an index register and a displacement.
* **EA:** $[DI] + Displacement$
    $$EA = 10A5H + 1B57H = 2BFAH$$
* **PA Calculation:**
    $$PA = (2100H \times 10H) + 2BFAH$$
    $$PA = 21000H + 2BFAH = 23BFAH$$
* **Result:** **EA = $2BFAH$**, **PA = $23BFAH$**

---

### **4. Based Indexed Addressing Mode**
The EA is the sum of a base register and an index register.
* **EA:** $[BX] + [DI]$
    $$EA = 0158H + 10A5H = 11FDH$$
* **PA Calculation:**
    $$PA = (2100H \times 10H) + 11FDH$$
    $$PA = 21000H + 11FDH = 221FDH$$
* **Result:** **EA = $11FDH$**, **PA = $221FDH$**

---

### **5. Based Indexed with Displacement Addressing Mode**
The EA is the sum of the base register, the index register, and the displacement.
* **EA:** $[BX] + [DI] + Displacement$
    $$EA = 0158H + 10A5H + 1B57H = 2D54H$$
* **PA Calculation:**
    $$PA = (2100H \times 10H) + 2D54H$$
    $$PA = 21000H + 2D54H = 23D54H$$
* **Result:** **EA = $2D54H$**, **PA = $23D54H$**


---

### **Summary Table for Exam**

| Addressing Mode | Effective Address (EA) | Physical Address (PA) |
| :--- | :--- | :--- |
| **Register Indirect** | $0158H$ | $21158H$ |
| **Based** | $1CAFH$ | $22CAFH$ |
| **Indexed** | $2BFAH$ | $23BFAH$ |
| **Based Indexed** | $11FDH$ | $221FDH$ |
| **Based Indexed + Disp** | $2D54H$ | $23D54H$ |

Would you like me to explain the hexadecimal addition steps for any of these specific calculations?












# Question 2 write an Assembly language program to add two numbers for 7 marks
For a university exam, a 7-mark answer requires more than just the code. You should provide the **Algorithm**, the **Program**, and an **Explanation** of the registers used.

In 8086 Assembly, we typically use the `AX` (Accumulator) register for arithmetic operations.

---

### **1. Algorithm**
1.  **Initialize** the Data Segment (DS).
2.  **Load** the first number from memory into the `AL` or `AX` register.
3.  **Add** the second number from memory to the register.
4.  **Store** the result (sum) back into a memory location.
5.  **Terminate** the program using the DOS interrupt `INT 21H`.

---

### **2. Assembly Language Program (ALP)**

```assembly
; Program to add two 16-bit numbers
DATA SEGMENT
    NUM1 DW 1234H       ; First 16-bit number
    NUM2 DW 0002H       ; Second 16-bit number
    SUM  DW ?           ; Variable to store result
DATA ENDS

CODE SEGMENT
    ASSUME CS:CODE, DS:DATA

START:
    ; Initialize Data Segment
    MOV AX, DATA
    MOV DS, AX

    ; Perform Addition
    MOV AX, NUM1        ; Load NUM1 into AX register
    ADD AX, NUM2        ; Add NUM2 to AX (AX = AX + NUM2)
    
    ; Store Result
    MOV SUM, AX         ; Move result from AX to SUM variable

    ; Terminate Program
    MOV AH, 4CH         ; DOS function to terminate
    INT 21H             ; Call Interrupt

CODE ENDS
END START
```

---

### **3. Detailed Explanation (Marks Fetching Points)**

* **Registers Used:**
    * **AX (Accumulator):** Used as the primary register for the addition operation.
    * **DS (Data Segment):** Used to point to the memory location where our numbers are stored.
* **Key Instructions:**
    * **MOV:** Transfers data from source to destination.
    * **ADD:** Adds the source operand to the destination operand and stores the result in the destination.
    * **INT 21H:** A software interrupt used to return control back to the Operating System (DOS).
* **Variable Definitions:**
    * **DW (Define Word):** Used to allocate 2 bytes (16 bits) of memory for each number.



---

### **Pro-Tip for Exams:**
If the question asks for the addition of **8-bit** numbers, simply change `DW` to `DB` (Define Byte) and use the 8-bit registers `AL` and `BL` instead of `AX` and `BX`. This shows the examiner you understand the difference in data widths.