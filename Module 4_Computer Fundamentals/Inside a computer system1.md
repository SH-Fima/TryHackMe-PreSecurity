# Task 1

# Introduction

Welcome to the first room of the **Computer Fundamentals** module!  

Before we discuss **security**, we first need to understand **what we are securing**.  

### Analogy: Defending a Castle
- Before protecting a castle, we must know:
  - The **layout** of the castle:
    - Treasure room
    - Food storage
    - Commander's quarters
  - Who **enters** and **how** they enter
  - Who has permission to take or put items (treasure, food, etc.)

> **Key takeaway:** Trying to defend what you don't understand is like defending a castle you have never seen.

---

## Room Focus
In this room, we will explore our "castle"—the **computer system**.  

We will cover:
- What a **computer** is
- Its **building blocks**
- How these components are **connected**

> After completing this room, you will have a general idea of how the components of a computer system **interact** to provide services to users.

> **Note:** We will keep it simple and focus on fundamentals without diving too deep into technical jargon.

---

## Learning Objectives
After completing this room, you will be able to:
- Recognize and understand the **functions of various computing components**

=========================================================================

# Task 2
# Inside a computer system

## Motherboard
The **motherboard** is like the **skeleton and nervous system** of the computer.  
It **holds all components in place** and **connects them together**.

### Key Points:
- Houses connectors for all major components:
  - **CPU socket**
  - **RAM slots**
  - **Expansion slots** (e.g., GPU, sound cards)
  - **Various ports** (USB, HDMI, Ethernet)
- Every other component plugs into or communicates through the motherboard.

> **Analogy:** Like our skeleton holds us upright and our nervous system connects everything, the motherboard does the same for a computer.



---

## CPU (Central Processing Unit)
The **CPU** is the brain of the computer.  

### Key Points:
- Executes instructions continuously (e.g., add numbers, process data)
- Modern CPUs have **multiple cores** for parallel processing
- Connects to the motherboard via the **CPU socket**

> **Analogy:** Like the brain executing thoughts and actions, the CPU executes the computer’s instructions.



---

## RAM (Random Access Memory)
**RAM** is the computer’s **short-term or working memory**.

### Key Points:
- Holds data the CPU needs **quick access to**
- **Volatile memory**: loses content when power is off
- Modern technologies include **DDR5** and **DDR6** for faster speeds

> **Analogy:** Like your brain keeping temporary information while working on a task.

---

## Storage Devices (SSD & HDD)
Storage is like **long-term memory**.

### HDD (Hard Disk Drive)
- Older technology with **moving parts**
- Lower performance but **high capacity at low cost**

### SSD (Solid State Drive)
- No moving parts; uses **memory chips**
- Much **faster** than HDD

### Key Points:
- Connect via **SATA cables** or **PCI Express slots**
- Store data permanently, even when power is off

> **Analogy:** Like long-term memories, data is stored here permanently.



---

## Network Adapter
Network adapters allow computers to **communicate with other systems**, like our vocal cords.

### Key Points:
- Can be **wired** or **wireless**
- Often **embedded in the motherboard**, or added as expansion cards
- Typically connect via **PCI Express ports**

> **Analogy:** Like vocal cords for communication with the environment.

## Power Supply Unit (PSU)
The **PSU** is like the **heart of the computer**, supplying energy to all components.

### Key Points:
- Provides **power to every system component**
- Must be **carefully matched** to system requirements
  - If the PSU cannot provide enough power, the system may fail
- Takes power from a wall outlet and distributes via:
  - **Main motherboard connector**
  - **Molex connectors**
  - Other peripheral connectors

> **Analogy:** Like the heart pumping blood to organs, the PSU ensures energy reaches all parts of the computer.



---

## Graphics Card (GPU)
The **graphics card** is like the **visual cortex of the brain**.

### Key Points:
- Processes visual information for display
- Receives data from the **operating system and programs**
- Outputs processed images to a **monitor**
- Connects to the motherboard via **PCI Express slots**

> **Analogy:** Just like our eyes send visual data to the brain for processing, the GPU processes visual data for the screen.



---

## Input and Output Devices (I/O Devices)
I/O devices allow computers to **receive information** and **communicate with the user**.

### Input Devices:
- Keyboards
- Mice
- Microphones
- Scanners

### Output Devices:
- Monitors
- Printers
- Speakers

### Connectivity:
- Common connectors: **USB**, **HDMI**, **DisplayPort**

> **Analogy:** Like our senses gather information for the brain to process and act upon, I/O devices let computers interact with the external world.

==============================================================================
# Task 3
# What happens when you press the start button

## Boot Process (Computer Startup)

Once all core components are installed, the computer system can **boot up**.

> **Analogy:** Just like we wake up in the morning and check if everything in our body is functioning before starting the day, a computer performs several checks before showing the operating system.

---

### Step 1: Press the Power Button
- Pressing the **power button** sends a signal to the **Power Supply Unit (PSU)**.
- The PSU then allows **electric power** to flow to all components.

> **Analogy:** Like waking up and receiving oxygen, which allows the body to start pumping blood and functioning.

---

### Step 2: Firmware Starts
- After power is supplied, the computer loads **firmware**.The motherboard firmware wakes up the hardware.
- The main firmware responsible for initializing hardware is called **UEFI (Unified Extensible Firmware Interface)**.
- Older systems used **BIOS**, which performs a similar function but is mostly replaced by UEFI.

> Firmware prepares the system so the hardware components can start working together.

---

### Step 3: Power-On Self Test (POST)
- UEFI runs a **Power-On Self Test (POST)**.
- POST checks whether critical components are:
  - Present
  - Properly configured
  - Functioning correctly
 

If something fails, the system may:
- Show an error message
- Produce **beep codes**
- Prevent the system from starting

> **Analogy:** Like our body checking if our organs are functioning properly when we wake up.

---

### Step 4: Select Boot Device
- UEFI searches for a device that contains the **Operating System**.
- It follows a **boot order list**, which determines the priority of devices.

Common boot devices:
- SSD
- HDD
- USB drive
- Network boot

> The system selects the first available device containing a valid OS.

---

### Step 5: Initiate Bootloader
- Once the boot device is found, the **bootloader** starts.
- The bootloader loads the **Operating System (OS)** from the storage device into **RAM**.
- After loading the OS, **UEFI transfers control to the operating system**.
- The OS is stored in SSD/HDD but runs in RAM after booting.

At this point:
- The OS starts running
- The user interface appears
- The computer is ready to use

