# Task 2
# Representing color

# 🖥️ How Computers Represent Colors and Numbers

---

## 📌 Introduction

Computers operate using only **two states**:
- **0 (OFF)**
- **1 (ON)**

Think of it like:
- 💡 Lamp OFF → 0  
- 💡 Lamp ON → 1  

Using just these two values, computers represent **numbers, colors, images, and all data**.

---

## 🌍 Human vs Computer Number Systems

### 🔢 Decimal System (Base 10)

Humans use the decimal system:
- Digits: **0–9**

Examples:
- 17, 99, 239, 3049

Used in:
- Counting
- Measuring
- Money
- Time (e.g., jogging for 23 minutes)

---

### 💻 Binary System (Base 2)

Computers use binary:
- Digits: **0 and 1**

Reason:
- Hardware only understands **ON (1)** and **OFF (0)**

Example: 1011 (binary) = 11 (decimal)

---

## 🎯 Learning Objectives

- Representing 8 colors  
- Representing 16 million colors  
- Understanding binary numbers  
- Understanding hexadecimal numbers  
- (Optional) Octal numbers  

---

# 🎨 Computer Color Representation (RGB)

---

## 🎨 3. How Computers Represent Colors

Computers use a system called **RGB (Red, Green, Blue)**.

Every color is made by mixing:
- Red light
- Green light
- Blue light

Think of it like **3 switches (or knobs)**:
- One for Red
- One for Green
- One for Blue

---

## 🌈 4. First 8 Colors (3-bit system)

Each color can be:
- ON (1)
- OFF (0)

So total combinations:
2 × 2 × 2 = 8 colors

### 🎨 Color Table

| Binary | Meaning              | Color   |
|--------|---------------------|---------|
| 000    | All OFF             | Black   |
| 001    | Blue ON             | Blue    |
| 010    | Green ON            | Green   |
| 100    | Red ON              | Red     |
| 011    | Green + Blue        | Cyan    |
| 101    | Red + Blue          | Magenta |
| 110    | Red + Green         | Yellow  |
| 111    | All ON              | White   |

---
# 🚀 5. From 8 Colors to 16 Million Colors

8 colors are not enough for real images.

So instead of just ON/OFF, each color gets **many levels**.

### 🎯 Each Color Has 256 Levels

- Red → 256 levels  
- Green → 256 levels  
- Blue → 256 levels  

---

### 🔢 Total Colors


256 × 256 × 256 = 16,777,216 colors

👉 That’s more than **16 million colors**.

---

## 🧠 6. Bits and Bytes

- **1 bit** = 0 or 1  
- **8 bits = 1 byte (or octet)**  

---

### 📌 Why 256?

2⁸ = 256

👉 So 8 bits can store 256 values.

---

### 🎨 Full Color Structure

Each color uses:
- 8 bits for Red  
- 8 bits for Green  
- 8 bits for Blue  

Total:

3 × 8 bits = 24 bits (3 bytes)


---

### 📌 Example (Binary Color)


10100011 11101010 00101010


Breakdown:
- First 8 bits → Red  
- Next 8 bits → Green  
- Last 8 bits → Blue  

---

## 🔡 7. Hexadecimal System (Base 16)

Binary numbers are too long, so we use **hexadecimal**.

---

### 📌 Digits


0–9 and A–F


Where:
- A = 10  
- B = 11  
- C = 12  
- D = 13  
- E = 14  
- F = 15  

---

### 🔁 Important Rule

👉 **1 hex digit = 4 bits**

---

### 🔢 Hex Table

| Hex | Binary |
|-----|--------|
| 0   | 0000   |
| 1   | 0001   |
| 2   | 0010   |
| 3   | 0011   |
| 4   | 0100   |
| 5   | 0101   |
| 6   | 0110   |
| 7   | 0111   |
| 8   | 1000   |
| 9   | 1001   |
| A   | 1010   |
| B   | 1011   |
| C   | 1100   |
| D   | 1101   |
| E   | 1110   |
| F   | 1111   |

---

### 🎨 Example Conversion

Binary:

10100011 11101010 00101010


Hex:

A3EA2A


👉 Much shorter and easier to use.

---

### 💻 Color Format


#RRGGBB


Example:

#A3EA2A


- RR → Red  
- GG → Green  
- BB → Blue  

---

## 🧮 8. (Optional) Octal System

- Base: 8  
- Digits: 0–7  

Example:

10 (octal) = 8 (decimal)


---

## ⚙️ 9. How Computers Calculate

Even math is done in binary.

Example:

5 + 3

Binary:
101 + 011 = 1000


Result:

8 (decimal)


---

## 📌 Final Summary

- Computers use **0 and 1 (binary)**
- A **bit** = single 0 or 1  
- **8 bits = 1 byte**
- Colors use **RGB system**
- 3 bits → 8 colors  
- 24 bits → 16 million colors  
- Each color = 3 bytes  
- Hexadecimal makes binary easier  

=========================================================
# Task 3
# From decimal to hexadecimal

## 📌 1. Why Humans Use Decimal and Computers Use Binary

### Human Decimal System (Base-10)
- Humans have **10 fingers**, which is why we naturally use **decimal (0–9)**.
- Example: 213 in decimal = 2 × 100 + 1 × 10 + 3 × 1

### Computer Binary System (Base-2)
- Computers only understand **two “states”**:
  1. Low and High voltage (transistor logic)
  2. North and South polarity (magnetic storage)
  3. Light presence (fiber optics)
- Low / OFF = 0  
- High / ON = 1  

💡 Example (transistor):
- Low voltage: 0–0.8V → 0  
- High voltage: 2–5V → 1  

**Key point:** The physical representation may differ, but computers always store **0 or 1**.

---

## 🧮 2. Bits and Number of States

| Bits | States Represented |
|------|------------------|
| 1    | 2 states (0,1)   |
| 8    | 256 states        |

- **1 bit** → 2 values  
- **8 bits = 1 byte → 256 values**

---

## 🔢 3. Decimal System Representation (Base-10)

Example: **213**  

213 = 2×10² + 1×10¹ + 3×10⁰


- 10² = 100  
- 10¹ = 10  
- 10⁰ = 1  

✅ So 213 = 2×100 + 1×10 + 3×1  

---

## 💻 4. Binary Numbers (Base-2)

- Only digits **0 and 1**  
- Powers of 2 are used instead of powers of 10  

Example: **1001 (binary)**  

1001 = 1×2³ + 0×2² + 0×2¹ + 1×2⁰
= 8 + 0 + 0 + 1
= 9 (decimal)


---

### 🔹 Binary Conversion Examples

| Binary | Decimal Calculation                        | Decimal |
|--------|--------------------------------------------|---------|
| 0000   | 0×2³ + 0×2² + 0×2¹ + 0×2⁰                | 0       |
| 0001   | 0×2³ + 0×2² + 0×2¹ + 1×2⁰                | 1       |
| 0010   | 0×2³ + 0×2² + 1×2¹ + 0×2⁰                | 2       |
| 0011   | 0×2³ + 0×2² + 1×2¹ + 1×2⁰                | 3       |
| 1100   | 1×2³ + 1×2² + 0×2¹ + 0×2⁰                | 12      |
| 1101   | 1×2³ + 1×2² + 0×2¹ + 1×2⁰                | 13      |
| 1110   | 1×2³ + 1×2² + 1×2¹ + 0×2⁰                | 14      |
| 1111   | 1×2³ + 1×2² + 1×2¹ + 1×2⁰                | 15      |

💡 Tip: **Rightmost digit → 2⁰**, next → 2¹, and so on.

---

## 🔡 5. Hexadecimal System (Base-16)

- Hex uses digits **0–9 and A–F**  
- Each hex digit represents **4 bits**  

| Decimal | Hex | Binary  |
|---------|-----|---------|
| 0       | 0   | 0000    |
| 1       | 1   | 0001    |
| 2       | 2   | 0010    |
| 3       | 3   | 0011    |
| 4       | 4   | 0100    |
| 5       | 5   | 0101    |
| 6       | 6   | 0110    |
| 7       | 7   | 0111    |
| 8       | 8   | 1000    |
| 9       | 9   | 1001    |
| 10      | A   | 1010    |
| 11      | B   | 1011    |
| 12      | C   | 1100    |
| 13      | D   | 1101    |
| 14      | E   | 1110    |
| 15      | F   | 1111    |

---

### 🔹 Hex → Decimal Example

Hex: **9BDF**


9BDF = 9×16³ + 11×16² + 13×16¹ + 15×16⁰
= 9×4096 + 11×256 + 13×16 + 15×1
= 36,864 + 2,816 + 208 + 15
= 39,903 (decimal)


---

## 🐙 6. Octal Numbers (Base-8)

- Uses digits **0–7**  
- Each octal digit represents **3 bits**  

| Decimal | Octal | Binary |
|---------|-------|--------|
| 0       | 0     | 000    |
| 1       | 1     | 001    |
| 2       | 2     | 010    |
| 3       | 3     | 011    |
| 4       | 4     | 100    |
| 5       | 5     | 101    |
| 6       | 6     | 110    |
| 7       | 7     | 111    |

---

### 🔹 Octal → Decimal Example

Octal: **357**


357 = 3×8² + 5×8¹ + 7×8⁰
= 3×64 + 5×8 + 7×1
= 192 + 40 + 7
= 239 (decimal)


---

