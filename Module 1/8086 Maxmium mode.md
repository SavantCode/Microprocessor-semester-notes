![alt text](image-6.png)

![alt text](image-9.png)
![alt text](image-7.png)
![alt text](image-8.png)

In **Maximum Mode**, the 8086 is designed for multiprocessor environments where it shares the system bus with other processors (like the 8087 co-processor). This mode is activated by connecting the $MN/\overline{MX}$ pin to **Ground (GND)**. 

Since the 8086 no longer generates its own control signals in this mode, an external **Bus Controller** is required.

---

## **1. 8288 Bus Controller**
This is the most critical addition in Maximum Mode.
* **Purpose:** It monitors the **Status Signals** ($\overline{S_0}, \overline{S_1}, \overline{S_2}$) from the 8086 and generates the necessary system control bus signals.
* **Signals Generated:** It provides command signals like $\overline{MRDC}$ (Memory Read), $\overline{MWTC}$ (Memory Write), $\overline{IORC}$ (I/O Read), and $\overline{IOWC}$ (I/O Write).
* **Control Signals:** It also generates the **ALE** (Address Latch Enable), **DEN** (Data Enable), and **DT/R** (Data Transmit/Receive) signals which were handled by the CPU in Minimum Mode.



---

## **2. Status Signals ($\overline{S_2}, \overline{S_1}, \overline{S_0}$)**
These three pins provide the 8288 with information about what the CPU is doing.
* **Decoding:** The 8288 decodes these to determine the type of bus cycle:
    * **$000$:** Interrupt Acknowledge
    * **$001$:** Read I/O Port
    * **$010$:** Write I/O Port
    * **$011$:** Halt
    * **$100$:** Code Access (Fetch)
    * **$101$:** Read Memory
    * **$110$:** Write Memory
    * **$111$:** Passive (No bus activity)

---

## **3. Queue Status Signals ($QS_1, QS_0$)**
Since Maximum Mode often involves co-processors, the system needs to know the status of the internal 8086 instruction queue.
* **$00$:** No Operation (Queue is idle).
* **$01$:** First byte of an opcode is fetched from the queue.
* **$10$:** Queue is empty.
* **$11$:** Subsequent byte (not the first) is fetched from the queue.

---

## **4. Request/Grant Pins ($\overline{RQ}/\overline{GT_0}$ and $\overline{RQ}/\overline{GT_1}$)**
These replace the HOLD/HLDA pins used in Minimum Mode.
* **Function:** They are used by other local masters (like the 8087 or 8089) to request the bus.
* **Bidirectional:** These are single-line bidirectional pins. A processor sends a pulse to **Request** the bus, and the 8086 sends a pulse back to **Grant** control. A final pulse from the requester signals the **Release** of the bus.

---

## **5. Support Chips (8284, 8282, 8286)**
While these chips are also used in Minimum Mode, their control source changes:
* **8284 Clock Generator:** Still provides CLK, RESET, and READY.
* **8282 Address Latches:** Now receive the **ALE** signal from the **8288 Bus Controller** instead of the CPU.
* **8286 Transceivers:** Now receive **DEN** and **DT/R** from the **8288 Bus Controller**.

---

## **Summary Table for Exam**

| Component | Function in Maximum Mode |
| :--- | :--- |
| **8288 Bus Controller** | Generates all bus control and command signals. |
| **Status Pins ($\overline{S_0}-\overline{S_2}$)** | Tells the 8288 which bus cycle to execute. |
| **$\overline{RQ}/\overline{GT}$** | Handles bus access requests from co-processors. |
| **$\overline{LOCK}$** | Prevents other processors from taking the bus during critical tasks. |
| **$QS_0, QS_1$** | Indicates the status of the internal instruction queue. |



Since you're prepping for exams, would you like a quick list of the differences between the control signals of Minimum and Maximum mode?