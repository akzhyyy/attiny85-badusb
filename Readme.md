# ATtiny85 BadUSB / HID Injection PoC — Physical Security Lab

> ⚠️ **DISCLAIMER & ETHICAL USE**
> This project is strictly for **educational, portfolio, and authorized security testing** purposes in an isolated local lab environment.
> - Test **only** on devices you personally own or have explicit written permission to test.
> - Do **not** use this against third-party systems, networks, or devices.
> - No real credentials, exfiltration logic, or active malware/persistence payloads are included in this repository.
> - Unauthorized access or credential interception is illegal and unethical.

---

## 📌 Project Overview

A low-cost USB **HID (Human Interface Device) injection** Proof-of-Concept built on an **ATtiny85 (Digispark)** microcontroller. 

This project demonstrates how a small microcontroller can emulate a USB keyboard and automate keystroke injection on a target endpoint (BadUSB concept). In an isolated local lab, it is used to simulate physical-access attacks covering two post-access scenarios:

1. **Local Wi-Fi Profile Enumeration (Lab Demo):** Triggering native Windows commands to demonstrate how locally cached wireless profile metadata could be exposed if an endpoint is left unlocked/accessible.
2. **Simulated Post-Exploitation / Backdoor Execution (Benign Demo):** Automating the launch of a harmless lab marker script to demonstrate command execution and discuss real-world post-exploitation and persistence risks.

---

## 🎯 Objectives

- Understand USB HID spoofing and keystroke injection fundamentals.
- Demonstrate why **physical access = potential endpoint compromise**.
- Simulate post-access command execution in a controlled, ethical sandbox.
- Document the attack chain from plug-in to execution.
- Provide clear **defensive controls and remediation guidance** for endpoints.

---

## 🛠️ Hardware & Software Requirements

### Hardware
- ATtiny85 / Digispark board
- USB-A connector (if using a raw ATtiny85)
- Isolated Windows test machine or Virtual Machine (personally owned)

### Software
- Arduino IDE
- Digispark board support package (`Digistump AVR Boards`)
- Windows test environment (for native command/script demonstration)

---

## ⚙️ How It Works (High Level)

1. **Firmware Flash:** The ATtiny85 is flashed via Arduino IDE to act as a USB HID keyboard.
2. **Plug-in & Enumeration:** When inserted into the lab machine, the device is recognized as a standard keyboard.
3. **Keystroke Injection:** The firmware waits briefly for USB enumeration, then injects keystrokes to open a command execution dialog (`Win + R`).
4. **Scenario Execution:**
   - **Scenario A:** Runs native Windows `netsh wlan` commands in the lab to demonstrate local wireless profile metadata exposure.
   - **Scenario B:** Launches a benign local demo script (e.g., `notepad.exe` or a local marker file) to simulate post-exploitation script execution safely without causing harm.
5. **Documentation:** Findings, attack path, and defensive mitigations are recorded.

---

## 🛡️ Defensive Controls & Mitigations

If a physical HID device can execute commands in seconds, endpoint controls must assume physical access is a real threat vector:

- **USB Device Control:** Block unauthorized USB HID and mass-storage devices via Group Policy (GPO) or endpoint management tools.
- **Application Control:** Use AppLocker / Windows Defender Application Control (WDAC) to restrict CMD, PowerShell, and script execution for standard users.
- **Least Privilege:** Ensure endpoints do not run under administrative accounts by default.
- **EDR / Monitoring:** Alert on rapid, unusual keystroke automation, unexpected process creation, and suspicious script launches.
- **Credential Hygiene:** Avoid storing unnecessary Wi-Fi/network credentials on shared or portable endpoints.
- **Physical Security:** Lock workstations, disable unused USB ports, and enforce user awareness training against rogue USB drops.
- **Network Controls:** Segment networks and restrict egress traffic to minimize post-exploitation impact.

---

## 📂 Repository Structure

```text
attiny85-badusb-hid-poc/
├── firmware/
│   └── attiny85_hid_demo.ino   # Sanitized HID injection sketch (lab demo only)
├── scripts/
│   └── benign_marker_demo.bat  # Harmless local lab demonstration script
├── docs/
│   └── attack_workflow.md      # High-level workflow and defensive notes
├── README.md
└── SECURITY.md
