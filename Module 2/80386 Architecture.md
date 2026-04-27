# Architecture of Intel 80386 Microprocessor
![alt text](image.png)

## Introduction
The **Intel 80386** is a 32-bit microprocessor introduced in October 1985 as an advanced version of the 80286. It supports 32-bit operations, has 32-bit data and address buses, and can address up to 4 GB of physical memory. Its key features include **multitasking**, **memory protection**, and **high-speed processing** using pipelining.

---

## Overall Architecture
The 80386 architecture consists of **six major functional units** that operate in parallel using a **3-stage pipeline (Fetch–Decode–Execute)**. This parallelism improves system performance by reducing execution time.

### Functional Units:
1. Bus Interface Unit (BIU)  
2. Code Prefetch Unit  
3. Instruction Decode Unit  
4. Execution Unit  
5. Memory Management Unit (MMU)  

---

## 1. Bus Interface Unit (BIU)
- Provides a **32-bit address bus** and **32-bit bidirectional data bus**.  
- Generates control signals for memory and I/O operations.  
- Fetches instructions and data from memory based on priority.  
- Interfaces with peripheral devices and coprocessors.  

---

## 2. Code Prefetch Unit
- Fetches instructions from memory in advance.  
- Stores them in a **16-byte prefetch queue**.  
- Improves performance by reducing instruction wait time.  
- Fetches instructions sequentially, sometimes fetching parts of multiple instructions at once.  
- Has lower priority than data transfer operations.  

---

## 3. Instruction Decode Unit
- Decodes instructions from the prefetch queue.  
- Converts machine-level instructions into a form understandable by the processor.  
- Sends decoded instructions to the execution unit.  

---

## 4. Execution Unit (EU)
- Executes decoded instructions.  
- Contains a **32-bit ALU** for arithmetic and logical operations.  
- Includes:  
  - 8 general-purpose registers  
  - 8 special-purpose registers  
- Responsible for data processing and address calculations.  

---

## 5. Memory Management Unit (MMU)
The MMU is responsible for efficient and secure memory handling. It consists of:

### a) Segmentation Unit
- Divides memory into segments.  
- Provides **memory protection** using **4 privilege levels (PL0–PL3)**:  
  - PL0: Highest priority (Operating System)  
  - PL3: Lowest priority (User programs)  
- Controls access to data and code based on privilege level.  

### b) Paging Unit
- Converts **linear addresses into physical addresses**.  
- Divides memory into fixed-size pages (4 KB each).  
- Supports **virtual memory** and **multitasking**.  
- Only required pages are loaded into memory, reducing memory usage.  

---

## Pipelining in 80386
- Uses a **3-stage pipeline**:
  1. Fetch  
  2. Decode  
  3. Execute  
- Allows simultaneous processing of instructions.  
- Increases overall system performance and throughput.  

---

## Operating Modes (Brief)
- **Real Mode**: Compatible with 8086  
- **Protected Mode**: Supports advanced features like multitasking and memory protection  
- **Virtual 8086 Mode**: Runs multiple 8086 programs simultaneously  

---

## Versions of 80386
- **80386DX**:  
  - 32-bit data bus  
  - Full performance version  

- **80386SX**:  
  - 16-bit data bus  
  - Used for upgrading older 16-bit systems  

---

## Conclusion
The 80386 microprocessor architecture introduced significant advancements such as **32-bit processing**, **pipelining**, **memory protection**, and **multitasking support**. Its efficient design and parallel functional units made it a major milestone in microprocessor development.