For a university-level examination, your answer should follow a logical flow: defining the architecture, explaining the unique banking concept, detailing the hardware connections, and providing the memory map logic.
![alt text](image-6.png)
![alt text](image-5.png)
---


## **Interfacing ROM with Intel 8086 Microprocessor**

### **1. Introduction**
In an 8086 system, **ROM (Read Only Memory)** is used to store permanent programs like the System BIOS or Monitor Program. The 8086 has a **20-bit address bus** (1 MB memory space) and a **16-bit data bus**. To utilize the full data bus width, ROM is interfaced using a **Memory Banking** technique.

---

### **2. Memory Banking Concept**
The 1 MB memory space is physically partitioned into two 512 KB banks:
* **Even Bank (Lower Bank):** Contains even-addressed bytes ($00000H, 00002H, \dots$). It is connected to the lower data bus **$D_0 - D_7$** and is activated when **$A_0 = 0$**.
* **Odd Bank (Upper Bank):** Contains odd-addressed bytes ($00001H, 00003H, \dots$). It is connected to the upper data bus **$D_8 - D_{15}$** and is activated when **$\overline{BHE} = 0$**.



---

### **3. Necessary Hardware Components**
To interface ROM with the 8086, the following chips are typically used:
1.  **Address Latches (74LS373):** Used to demultiplex the $AD_0 - AD_{15}$ lines to provide a stable address.
2.  **Address Decoder (74LS138):** Decodes higher-order address lines ($A_{15} - A_{19}$) to generate the **Chip Select ($\overline{CS}$)** signal for the ROM chips.
3.  **ROM Chips (e.g., 2764 EPROM):** Two identical chips are used—one for the Even Bank and one for the Odd Bank.

---

### **4. Interfacing Diagram and Connections**



#### **Key Connections:**
* **Address Lines:** $A_1$ to $A_n$ are connected to the address pins of both ROM chips. $A_0$ and $\overline{BHE}$ are used for bank selection.
* **Data Lines:** * Even ROM Data Pins ($O_0 - O_7$) $\rightarrow$ **$D_0 - D_7$** of 8086.
    * Odd ROM Data Pins ($O_0 - O_7$) $\rightarrow$ **$D_8 - D_{15}$** of 8086.
* **Read Control:** The **$\overline{RD}$** signal of the 8086 is connected to the **$\overline{OE}$ (Output Enable)** of the ROM chips.
* **Selection Logic:** The Chip Enable ($\overline{CE}$) for each bank is derived as follows:
    * **Even Bank $\overline{CE}$** = Output of Decoder + $A_0$
    * **Odd Bank $\overline{CE}$** = Output of Decoder + $\overline{BHE}$

---

### **5. Memory Mapping for ROM**
In 8086 architecture, the **ROM must be located at the top of the memory map** (ending at FFFFFH). This is because, upon **RESET**, the 8086 automatically begins execution at the physical address **FFFF0H**. If ROM is not present at this address, the system will fail to boot.

**Example (16 KB ROM Interface):**
* Total Memory: 16 KB (Two 8 KB chips).
* Address Range: **FE000H to FFFFFH**.
* The Decoder is configured to activate the $\overline{CS}$ only when the address falls within this specific range.

---

### **6. Operation Summary**
| $\overline{BHE}$ | $A_0$ | Type of Access | Bank(s) Active |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 16-bit Word Read | Both Even and Odd ROMs |
| 0 | 1 | 8-bit Byte Read (Odd) | Only Odd Bank ROM |
| 1 | 0 | 8-bit Byte Read (Even) | Only Even Bank ROM |

---

### **7. Conclusion**
The interfacing of ROM with the 8086 is characterized by the use of **$\overline{BHE}$** and **$A_0$** signals for bank selection and placing the ROM at the **highest address locations** for successful system initialization. Unlike RAM, the **$\overline{WR}$** signal is never connected to ROM chips.