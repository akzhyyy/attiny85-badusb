# ATtiny85 BadUSB — Wi-Fi Credential Extraction PoC (Educational Lab)

> ⚠️ **Disclaimer:** This project is for **educational and authorized security testing only**. Test only on devices you own or have explicit written permission to test. Unauthorized use is illegal and unethical.

## Overview
A low-cost USB HID injection device built on an **ATtiny85 (Digispark)** microcontroller. Simulates a physical-access (BadUSB / USB drop) scenario against a local Windows test machine to demonstrate how locally saved Wi-Fi profiles can be exposed through automated keystroke injection.

## Hardware Requirements
- ATtiny85 / Digispark board
- USB-A connector (if using raw ATtiny85)
- Personal lab machine (Windows)
- Arduino IDE with Digispark board package

## How It Works (High Level)
1. ATtiny85 is flashed to act as a **USB HID keyboard**.
2. Upon plug-in, it injects keystrokes to open a command prompt and run native Windows commands (`netsh wlan`) on the lab machine.
3. Saved Wi-Fi profile metadata is exported in the controlled environment for analysis.
4. Findings and attack path are documented for defensive review.

## Defensive Takeaways
- Disable or restrict unauthorized USB mass storage/HID devices via Group Policy.
- Use endpoint DLP and USB port control solutions.
- Apply least-privilege accounts and restrict command prompt/PowerShell access.
- Enforce physical security controls and user awareness training.
- Consider credential hygiene — do not leave sensitive network credentials unnecessarily cached on shared machines.

## Ethical Use
- No real user data or third-party credentials are included in this repo.
- Do not upload actual exported credentials or personal SSIDs/passwords to GitHub.
- Use only in isolated, owned, or explicitly authorized environments.
