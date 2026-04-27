Great — this is usually asked as a **short/medium (8–12 marks) question**, but you can write it in **full 14-mark format** like this 👇

---

# 📘 Interfacing of ROM with Intel 8086

---

## 🔹 1. Introduction

**Interfacing of ROM** means connecting ROM memory to the Intel 8086 microprocessor so that the processor can:

* **Read permanent data/instructions**
* Execute programs stored in ROM

👉 ROM is **non-volatile memory** → data is permanent.

---

## 🔹 2. Need for ROM Interfacing

* 8086 requires memory to:

  * Store **boot program**
  * Store **BIOS routines**

* ROM chips are:

  * Smaller in size
  * Usually **8-bit wide**

👉 So interfacing is required to:

* Match **16-bit CPU with 8-bit ROM**
* Assign correct **address range**
* Enable proper **read operation**

---

## 🔹 3. Basic Concept of ROM Interfacing

### 🧠 Key Idea:

* ROM is **read-only**
* No write operation required

👉 Only **RD̅ signal is used** (WR̅ is not used)

---

## 🔹 4. Memory Banking in ROM

![Image](https://ece-research.unm.edu/jimp/310/slides/8086_memory3-2.gif)

![Image](https://i.sstatic.net/OTfyL.png)

![Image](https://static.righto.com/images/8086-ad-pins/patent-diagram.png)

![Image](https://static.righto.com/images/8086-prefetch/8086-block-diagram-w750.jpg)

### 🧠 Explanation:

To match 16-bit data bus:

* Use **two ROM chips**:

  * Even bank → D0–D7
  * Odd bank → D8–D15

---

### 🔸 Bank Selection:

| A0 | BHE̅ | Operation  |
| -- | ---- | ---------- |
| 0  | 1    | Even bank  |
| 1  | 0    | Odd bank   |
| 0  | 0    | Both banks |

---

## 🔹 5. Signals Used

### 🧩 Address Bus

* A0 – A19 → Select memory location

---

### 🧩 Data Bus

* D0 – D15 → Transfer data

---

### 🧩 Control Signals

| Signal | Function         |
| ------ | ---------------- |
| RD̅    | Read from ROM    |
| WR̅    | Not used         |
| M/IO̅  | Memory selection |
| BHE̅   | High byte enable |
| A0     | Low byte enable  |

---

## 🔹 6. Address Decoding

### 🧠 Definition:

Used to **select specific ROM chip** based on address.

---

### 🔸 Purpose:

* Assign ROM to a fixed memory location
* Avoid multiple chips responding

---

### 🔸 Example:

If ROM = 8KB:

* Needs **13 address lines (A0–A12)**
* Remaining lines → used for decoding

---

## 🔹 7. Interfacing Diagram

![Image](https://ece-research.unm.edu/jimp/310/slides/8086_memory2-1.gif)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2A_6XIrr_iSemYm8THw4Bxhg.png)

![Image](https://static.righto.com/images/8086-ad-pins/die-labeled.jpg)

![Image](https://static.righto.com/images/8086-ad-pins/pin-labeled-w600.jpg)

---

## 🔹 8. Steps for Interfacing ROM

### ✅ Step 1: Connect Address Lines

* A1–A? → ROM address pins
* A0 used for bank selection

---

### ✅ Step 2: Connect Data Lines

* Even bank → D0–D7
* Odd bank → D8–D15

---

### ✅ Step 3: Control Signal

* Use only **RD̅**
* WR̅ is not connected

---

### ✅ Step 4: Chip Select (CS)

* Generated using decoder
* Activates correct ROM chip

---

### ✅ Step 5: Bank Selection

* Using:

  * A0
  * BHE̅

---

## 🔹 9. Example (Important)

### 👉 Interface 8KB ROM

---

### 🧠 Calculation:

* 8KB = 2¹³ → need 13 address lines

---

### 🔸 Address Range:

👉 ROM is usually placed at **top memory**:

* **F0000H – FFFFFH**

---

### 🔸 Why top memory?

👉 Because:

* 8086 starts execution from **FFFF0H**
* This address must contain ROM instructions

---

## 🔹 10. Working of ROM Interfacing

### 🧠 Step-by-step:

1. CPU sends address
2. Decoder selects ROM
3. A0 & BHE̅ select bank
4. RD̅ activates read operation
5. Data sent to CPU

---

## 🔹 11. Example Operation

👉 Read 16-bit instruction from F0000H:

* A0 = 0 → even bank
* BHE̅ = 0 → odd bank
* Both banks active → full 16-bit instruction

---

## 🔹 12. Advantages

* Permanent storage
* No data loss
* Required for booting
* Reliable operation

---

## 🔹 13. Conclusion

Interfacing of ROM with 8086 allows the processor to access permanent programs using **address decoding, bank selection, and control signals**, ensuring proper execution of system instructions.

---

## ✅ Final Definition (Write in Exam)

👉
**“Interfacing of ROM with 8086 is the process of connecting read-only memory to the microprocessor using address bus, data bus, control signals, and decoding logic to enable reading of permanent data and instructions.”**

---

## 🔥 Quick Difference (RAM vs ROM — Bonus)

| Feature   | RAM          | ROM       |
| --------- | ------------ | --------- |
| Operation | Read + Write | Read only |
| Data      | Temporary    | Permanent |
| Signal    | RD̅, WR̅     | Only RD̅  |

---

