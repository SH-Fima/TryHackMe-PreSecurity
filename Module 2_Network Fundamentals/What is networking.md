# TASK 2

## What is a Network?
- A **network** is a group of devices connected to communicate with each other.
- Example: Devices like computers, smartphones, or servers connected together.

##  The Internet
- The **Internet** is a **giant network** composed of many smaller networks.

## 3. History of the Internet
- **ARPANET (Late 1960s)**: First network in action, funded by the US Defense Department.
- **World Wide Web (1989)**: Invented by **Tim Berners-Lee**, making the Internet usable for sharing and storing information globally.

## 4. Types of Networks
- **Private Network**: Small networks within the Internet (e.g., home or office networks).  
- **Public Network**: Networks connecting small networks together → The Internet.

## 5. Devices on Networks
- Devices use **labels** (like IP addresses) to identify themselves on a network.
=========================================================================================
# Task 3

## Why Devices Need Identification
- Devices must be **identifying** and **identifiable** on a network.
- Analogy with humans:
  - **Name** → can change (like a device’s IP address)
  - **Fingerprints** → unique and permanent (like a device’s MAC address)

## 2. Two Means of Device Identification
1. **IP Address**
2. **MAC Address** (Media Access Control) – similar to a device’s serial number

---

## 3. IP Addresses
- Used to **identify a host** on a network for a period of time.
- Format: Four **octets (8 bits)** (e.g., `192.168.1.77`)  
- **Characteristics**:
  - Can change between devices
  - Cannot be active more than once in the same network
  - Follow networking protocols to communicate correctly
              IP Address vs Internet Protocol
                 -An IP address is the number assigned to a device on a network.
                 -But IP (Internet Protocol) is the system and rules that make that address usable for communication.
- **Types**:
  - **Private IP** → identifies a device within a local network
  - **Public IP** → identifies a device on the Internet

- **Public IPs** are assigned by your ISP, usually at a monthly fee.
- **IPv4**: 2³² addresses (~4.29 billion)
- **IPv6**: 2¹²⁸ addresses (~340 trillion) – introduced due to IPv4 shortage

---

## 4. MAC Addresses
- Assigned to a device’s **network interface card** at the factory.
- Format: 12-character hexadecimal split by colons (`a4:c3:f0:85:ac:2d`)
  - First 6 characters → manufacturer
  - Last 6 characters → unique identifier
- **MAC Spoofing**:
  - A device can pretend to have another device’s MAC address
  - Can bypass poorly implemented security, e.g., firewalls trusting a MAC

=================================================================================

# Task 4

## Ping – Network Tool

- **Purpose:** Checks if a device or server is reachable and measures connection speed (latency).  
- **How it works:** Uses **ICMP (Internet Control Message Protocol)**:
  - **Echo Request:** Your device sends a packet to the target.  
  - **Echo Reply:** Target responds back.  
- **Output:** Shows round-trip time in milliseconds (ms), indicating how fast the connection is.  
EX: Check on terminal
        ping example.com/172.66.164.239