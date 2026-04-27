 **Addressing Modes**

In simple terms, **Addressing Modes** are the different ways the CPU can access data. Think of it as the different ways you can give someone a gift: you can hand it to them directly, tell them where it’s hidden, or give them a map to find it.



---

## 1. Immediate Addressing Mode
In this mode, the actual data (the operand) is provided directly in the instruction. It is fixed and cannot be changed while the program is running.
* **Sign:** Uses the `#` symbol.
* **Example:** `MOV A, #25H`
* **Meaning:** Move the decimal value 25 (hex) directly into the Accumulator.

---

## 2. Register Addressing Mode
Here, the data is stored in one of the internal registers ($R0$ to $R7$, $A$, or $B$). The instruction specifies which register to use. This is very fast because the CPU doesn't have to look into the "main memory."
* **Example:** `MOV A, R5`
* **Meaning:** Copy the contents of register $R5$ into the Accumulator.

---

## 3. Direct Addressing Mode
In this mode, you provide the **RAM address** (the "house number") where the data is staying. You aren't giving the value itself, but telling the CPU exactly where to go get it.
* **Range:** You can access internal RAM (00H to 7FH) and Special Function Registers.
* **Example:** `MOV A, 40H`
* **Meaning:** Go to RAM location `40H`, read whatever value is there, and copy it to the Accumulator.



---

## 4. Register Indirect Addressing Mode
This is a bit like a treasure hunt. A register ($R0$ or $R1$) acts as a **pointer**. It holds the *address* of the data, not the data itself.
* **Sign:** Uses the `@` symbol.
* **Example:** `MOV A, @R0`
* **Meaning:** Look at the value inside $R0$. Treat that value as an address. Go to that address in RAM and bring the data back to $A$.
* *Note:* Only $R0$ and $R1$ can be used for this mode.

---

## 5. Indexed Addressing Mode
This is used specifically to access data from the **Program Memory (ROM)**, usually for "Look-up Tables." It calculates the final address by adding two registers together.
* **Formula:** $Target Address = A + DPTR$ (or $PC$)
* **Example:** `MOVC A, @A+DPTR`
* **Meaning:** Add the value in $A$ to the value in $DPTR$. Go to that resulting address in ROM and move the byte found there into $A$. (The 'C' in `MOVC` stands for Code/ROM).

---

## Quick Comparison Table for Exams

| Mode | Syntax Example | Data Location | Speed |
| :--- | :--- | :--- | :--- |
| **Immediate** | `MOV A, #55H` | Inside the instruction | Fastest |
| **Register** | `MOV A, R2` | Inside $R0-R7$ | Very Fast |
| **Direct** | `MOV A, 70H` | Inside Internal RAM | Fast |
| **Indirect** | `MOV A, @R1` | RAM (Address in $R1$) | Moderate |
| **Indexed** | `MOVC A, @A+PC` | ROM (Program Memory) | Slowest |

---

### Tips for 14 Marks:
1.  **Draw the Memory Map:** Sketch a simple block representing RAM and show an arrow moving from a Register to a RAM location for "Indirect" mode.
2.  **Highlight the Symbol:** Emphasize that `#` is for Immediate and `@` is for Indirect.
3.  **Mention the 'C':** For Indexed mode, always mention `MOVC` because standard `MOV` doesn't work with ROM.

