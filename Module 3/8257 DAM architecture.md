**8257 DMA Controller**

![alt text](image-1.png)
---

## **1. External Interface Units**

### **Data Bus Buffer**
This is a **bidirectional, 8-bit, three-state buffer** that links the 8257 to the system data bus. In **Slave Mode**, it allows the CPU to program internal registers; in **Master Mode**, it enables the 8257 to send the upper 8 bits of the memory address to the system bus.

### **Read/Write Logic**
This unit manages communication between the CPU and the DMA controller. It uses the **$\overline{CS}$ (Chip Select)** and **$A_0-A_3$** lines to allow the CPU to select and initialize specific channel registers. It accepts the **$\overline{I/OR}$** and **$\overline{I/OW}$** signals to facilitate these register read/write operations.

---

## **2. Control and Command Logic**

### **Control Logic and Mode Set Register**
This serves as the central command center that generates timing and control signals. Once it receives a **DRQ** (DMA Request), it sends an **HRQ** (Hold Request) to the CPU. After the CPU responds with **HLDA** (Hold Acknowledge), this unit takes total control of the system bus and coordinates the data movement.

### **Priority Resolver**
This internal logic unit evaluates simultaneous requests from multiple peripherals. It can be programmed for **Fixed Priority** (serving Channel 0 first) or **Rotating Priority**, ensuring that high-demand devices are serviced efficiently without "starving" other channels.



---

## **3. The DMA Channels (CH 0 – CH 3)**

The 8257 contains **four independent DMA channels**, each acting as a dedicated path for a specific peripheral. Every channel consists of two vital 16-bit registers:

* **DMA Address Register:** This register is pre-loaded with the **starting memory address** where the data transfer should begin. It increments automatically after every byte transferred.
* **Terminal Count (TC) Register:** This register stores the **number of bytes** to be moved. The lower 14 bits act as a counter, while the upper 2 bits define the type of operation (Read, Write, or Verify).



---

## **4. Key Control Signals for Operation**

To manage the system bus successfully, the 8257 utilizes several specialized pins:
* **AEN (Address Enable):** This signal isolates the CPU from the system bus, informing other components that a DMA cycle—not a CPU cycle—is currently active.
* **ADSTB (Address Strobe):** This works with the Data Bus Buffer to latch the upper 8 bits of the address, completing the full 16-bit memory address.
* **TC (Terminal Count) Pin:** This output pulses **High** when the programmed number of bytes has been successfully transferred, signaling the end of the operation.

---

## **5. Step-by-Step Functional Flow (The Working)**

1.  **Programming Phase:** The CPU initializes the 8257 by loading the **Starting Address** and **Byte Count** into the specific channel registers.
2.  **Request Phase:** A peripheral requests a transfer by pulling its **DRQ** line High.
3.  **Bus Seizure:** The 8257 sends **HRQ** to the CPU. The CPU responds with **HLDA**, floating its buses to "hand over" control.
4.  **Data Transfer:** The 8257 activates **$\overline{DACK}$** (Acknowledge) for the peripheral. It then generates **$\overline{MEMR}$** and **$\overline{I/OW}$** (or vice versa) to move data directly between memory and I/O.
5.  **Completion:** After each byte, the Address Register increments and the Terminal Count decrements. When the count reaches zero, the **TC pin** is activated, and the 8257 releases the **HRQ** signal to return bus control to the CPU.



---

### **Exam Summary Table**

| Keyword | Definition / Importance |
| :--- | :--- |
| **Master Mode** | When the 8257 controls the bus and provides addresses. |
| **Slave Mode** | When the CPU treats the 8257 like a simple I/O device to program it. |
| **AEN Signal** | Prevents the CPU and other devices from interfering with the DMA bus. |
| **Terminal Count** | The signal that triggers the end of a data block transfer. |