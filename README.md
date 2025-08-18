# CAN-Bus-Replay-Spoofing
Python project for CAN bus replay/spoofing using ICSim

# CAN Bus Spoofing with ICSim (BMW Mode)

This project demonstrates basic CAN bus message spoofing using the **ICSim** (Instrument Cluster Simulator) by OpenGarages in **BMW mode**. It involves sending crafted messages to simulate activities like door operations and pointer (turn signal) movements on a virtual CAN interface.

## 🛠️ Setup

To get started, ensure you have [ICSim](https://github.com/zombieCraig/ICSim) cloned and installed. You’ll also need a Python virtual environment and the `python-can` module installed.

### 1. Create Virtual CAN Interface

Run:

./setup_vcan.sh

### 2. Launch the ICSim and Controller (BMW Mode)

Run:

./icsim -m bmw vcan0

./controls -m bmw vcan0

<img width="1301" height="891" alt="image" src="https://github.com/user-attachments/assets/4149f6ce-80ac-4904-a4f7-27b5712e5c4f" />

### 3. Run Replay Script

With your virtual environment activated and python-can installed, execute your Python script:

Run:

python3 can_replay.py --action sequence

| Action   | Description                   |
| -------- | ----------------------------- |
| left     | Sends a spoofed left message  |
| right    | Sends a spoofed right message |
| open     | Opens RF door                 |
| close    | Closes RF door                |
| loop     | to repeat all actions         |
