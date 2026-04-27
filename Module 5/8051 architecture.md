![alt text](image-17.png)
![alt text](Gemini_Generated_Image_a02eyla02eyla02e.png)
![alt text](image-16.png)
![alt text](image-18.png)


What is PSW? (Easy Definition)

* The Program Status Word (PSW) is an 8-bit register
* Shows the current condition (status) of the processor while executing a program.

After every operation, it updates signals like:

* Carry happened or not
* Result is valid or overflowed
* Which register set is active
![alt text](image-19.png)
The **Stack Pointer (SP)** is an 8-bit register (at address 81H) that manages temporary data storage in the internal RAM using the LIFO (Last-In, First-Out) principle. It automatically increments before a PUSH operation and decrements after a POP operation to track the top of the stack. Its primary role is to save the return address during subroutines and interrupts, ensuring the CPU can return to its original task.
![alt text](image-20.png)

The **Data Pointer (DPTR)** is a 16-bit register used to access external memory (RAM or ROM) and is the only user-accessible 16-bit register in the 8051. It consists of two 8-bit registers: **DPH** (Data Pointer High) and **DPL** (Data Pointer Low), which can be addressed individually at SFR addresses 83H and 82H. Its primary types or roles include acting as a base register for **indexed addressing** (e.g., `MOVC`) and as a 16-bit pointer for **external data transfer** (e.g., `MOVX`).

![alt text](image-21.png)


* DPTR (Data Pointer): A 16-bit register used to access external memory data. It consists of two 8-bit registers (DPH and DPL).

* PC (Program Counter): This 16-bit register keeps track of the address of the next instruction to be executed.

* PC Incrementer: This automatically increases the Program Counter value so the CPU can move to the next instruction in the sequence.
---
* Port Latches: These act as temporary buffers that hold data being sent to or received from the Port Drivers.

* Port Drivers: These provide the necessary electrical current to drive external devices connected to the pins (P0.0 through P3.7).
![alt text](image-22.png)
![alt text](image-23.png)
![alt text](image-24.png)
![alt text](image-25.png)
![alt text](image-26.png)
![alt text](image-27.png)
![alt text](image-28.png)

