# Task 1

# Character Encoding Notes

- Computers store everything as **numbers (binary bits)**.
- These numbers can also be grouped into **hexadecimal digits**.

## Characters as Numbers
- Letters, punctuation, and emojis are also stored as **numbers**.
- Each character is assigned a **specific numeric value**.

## Encoding
- An **encoding** is an agreed system that maps:
  - Numbers → Characters (like A, q, 5, !, 😊)

## Representation vs Encoding
- **Representation**:
  - Data is stored as bits and numbers in memory.

- **Encoding**:
  - The meaning of those numbers (which number = which character).

## Encoding Problem
- If different encodings are used:
  - Text may appear as **weird gibberish**.

### Reason:
- File saved with one encoding
- Opened with another encoding

## Key Idea
- A string is just a **sequence of numbers** stored in memory.
====================================================================
# Task 2

# ASCII
# Saving and Displaying Text in Computers

## 1. Computers only understand **0s and 1s**
- Every piece of data, including text, is stored as **binary numbers (bits)**.
- To display text, we need a way to map **bits → characters**.

---

## 2. Representing Text as Bits

- Example text: `TryHackMe`
- Each character is assigned a unique **binary code**.
- Agreement on the mapping is necessary so all computers interpret bits the same way.

### Example Mapping (ASCII)
| Character | Binary      |
|-----------|------------|
| T         | 01010100   |
| r         | 01110010   |
| y         | 01111001   |
| H         | 01001000   |
| a         | 01100001   |
| c         | 01100011   |
| k         | 01101011   |
| M         | 01001101   |
| e         | 01100101   |
| \n (Enter)| 00001010   |

- Stored on disk as:  01010100 01110010 01111001 01001000 01100001 01100011 01101011 01001101 01100101 00001010


- Human-readable form comes **only when the editor interprets the bits correctly**.

---

## 3. Using Hexadecimal

- Binary is hard to read → group 4 bits into **hexadecimal digits**.
- `TryHackMe` in hex:  54 72 79 48 61 63 6b 4d 65 0a


- Decimal is rarely used for this:  124 162 171 110 141 143 153 115 145 012


---

## 4. ASCII Encoding

- **ASCII** = American Standard Code for Information Interchange (1963)  
- Maps numbers **0–127** to English letters, digits, punctuation, and some control characters.
- Acts like a small **dictionary**: number ↔ character.

### ASCII Observations
- Letters, digits, and symbols are **in order**, making calculations easier.
  - Example: `a = 61`, `b = 62`, `c = 63` (hexadecimal)
  - Upper-case letters: `A = 41`, `B = 42`, `C = 43`  
- Special characters also have unique codes: `[ = 5B`, `\ = 5C`

---

## 5. Non-English Characters

- ASCII is limited to **7 bits → 128 characters** → only English letters.
- European languages need more symbols (é, ñ, ü, etc.).
- **Extended 8-bit ASCII** → 128 extra characters (total 256), but still not enough.
- **ISO/IEC 8859 series** standards cover various European languages:

| Standard      | Languages Covered                                | Examples             |
|---------------|-------------------------------------------------|--------------------|
| ISO-8859-1    | Western European                               | German (ß, ü), French (é), Spanish (ñ, ¿) |
| ISO-8859-2    | Central/Eastern European                        | Polish (ł, ń), Czech (č, ř), Romanian (ș, ț) |

- **Encoding mismatch problem:**  
  - If a file saved with **ISO-8859-1** is opened as **ISO-8859-2**, non-English letters may display incorrectly.

---

## 6. Key Ideas to Remember

1. Computers only store **numbers (bits)**.  
2. **Encoding** tells the computer **what number = what character**.  
3. ASCII is the original standard for **English text**.  
4. Hexadecimal is easier to read than raw binary.  
5. Extended encodings are needed for **non-English characters**.  
6. **Encoding mismatch** → gibberish characters.
=========================================================================

# Unicode

## 1. Limitations of ASCII

- ASCII: 7-bit standard → 128 characters  
  - Covers English letters, digits, punctuation  
- Cannot represent characters like: ñ, €, あ, ب  

### Extended ASCII
- Uses 8 bits → 256 characters  
- Regional variants exist (ISO-8859-1, ISO-8859-2, Windows-1252)  
- **Problem:** Encoding mismatch
  - Example: Ø saved in ISO-8859-1, opened in ISO-8859-2 → shows Ř
- Key lesson: **Sender and recipient must use the same encoding**

---

## 2. Limitations with Other Languages

- **Arabic:** >250 characters for ligatures & diacritics  
- **Japanese:**  
  - 2,136 Kanji = daily use  
  - JIS X 0208 defines 6,879 characters  
- **Chinese:**  
  - Educated natives recognize ~8,000 characters  
  - GB 18030-2022 defines >87,887 Hanzi  
- **Emoji** also require additional encoding  

- Conclusion: **ASCII or extended ASCII is not enough → need Unicode**

---

## 3. Unicode

- **Universal character encoding standard**  
- Assigns **unique code points** to all characters across languages  
- Supports:
  - Interchange, processing, display of diverse text  
  - Mixed-language files in a single document  
- Examples of Unicode code points:

| Character | Unicode Code Point |
|-----------|------------------|
| A         | U+0041           |
| Ω         | U+03A9           |
| あ        | U+3042           |
| 龍        | U+9F8D           |
| 😊        | U+1F60A          |
| ツ        | U+30C4           |
| ت         | U+062A           |
| ♞        | U+265E           |

- **Unicode 17.0**: ~157,000 characters, ~4,000 emoji sequences  

---

## 4. Unicode Encodings: UTF-8, UTF-16, UTF-32

| Encoding | Bytes per Character | Notes |
|----------|------------------|-------|
| UTF-8    | 1–4              | ASCII (U+0000 to U+007F) → 1 byte; non-ASCII uses 2–4 bytes; most common on the web |
| UTF-16   | 2 or 4           | Most common characters → 2 bytes; rare/emoji → 4 bytes |
| UTF-32   | 4                | Each code point uses 4 bytes; simplest but memory-heavy |

### Examples in UTF Encodings

| Character | UTF-8         | UTF-16            | UTF-32         |
|-----------|---------------|-----------------|----------------|
| A         | 41            | 0041             | 00000041       |
| 🔥        | F0 9F 94 A5   | D83D DD25        | 0001F525       |
| 龍        | E9 BE 8D      | 9F8D             | 00009F8D       |
| 😊        | F0 9F 98 8A   | D83D DE0A        | 0001F60A       |

- **Key takeaway:** Unicode + UTF encodings allow computers to represent **all human languages and emoji**, ensuring consistent text display across systems.

---

## 5. Important Notes

1. ASCII → English only, limited characters  
2. Extended ASCII → regional languages, causes mismatches  
3. Unicode → universal standard, supports all languages + emoji  
4. UTF-8 → most common, variable bytes (1–4)  
5. UTF-16 → 2 or 4 bytes, used for complex scripts  
6. UTF-32 → fixed 4 bytes, simplest but memory-intensive  

> Unicode makes text encoding **language-independent**, solves all ASCII limitations.