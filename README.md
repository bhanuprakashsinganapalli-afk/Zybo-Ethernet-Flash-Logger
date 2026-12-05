# Zybo Ethernet Flash Logger

A bare-metal data-logging system on the **Digilent Zybo Z7-10 (Xilinx Zynq-7000 SoC)**. It receives data over Ethernet (UDP), buffers it in DDR3 using DMA, and stores it in on-board **QSPI NOR flash**. A **Python/Tkinter host GUI** sends commands to the board to write, read, dump, count, search and erase logged data.

> Fields marked `TODO` are project-specific values (IP addresses, ports, packet formats, paths). Fill them in from your source before publishing.

---

## Table of Contents

1. [Features](#features)
2. [System Architecture](#system-architecture)
3. [Hardware Requirements](#hardware-requirements)
4. [Software Requirements](#software-requirements)
5. [Repository Structure](#repository-structure)
6. [Hardware Design (Vivado)](#hardware-design-vivado)
7. [Firmware (Vitis)](#firmware-vitis)
8. [Host GUI](#host-gui)
9. [Command Reference](#command-reference)
10. [Build and Run](#build-and-run)
11. [Testing and Validation](#testing-and-validation)
12. [Known Issues and Fixes](#known-issues-and-fixes)
13. [Troubleshooting](#troubleshooting)
14. [Future Work](#future-work)
15. [Author](#author)
16. [License](#license)

---

## Features

- Bare-metal firmware (no OS), written in C
- **LwIP RAW-mode** UDP server for command and data exchange
- **QSPI NOR flash driver** (Winbond W25Q128) with sector-aware erase and write
- **DMA + DDR3** buffering between the network stack and flash
- Host-side **Python/Tkinter GUI** with Write / Read / Dump / Count / Search / Erase operations
- Commands first validated with direct socket calls from the command line, then wrapped in the GUI
- JTAG-based debugging on the Zybo Z7-10

## System Architecture

```
 +--------------------+        UDP / Ethernet        +-------------------------------------------+
 |   Host PC          | <--------------------------> |  Zybo Z7-10 (Zynq-7000)                    |
 |  Python + Tkinter  |                              |                                           |
 |  GUI / socket cmds |                              |  PS: LwIP RAW UDP server (udp_perf_server) |
 +--------------------+                              |        |                                  |
                                                     |        v                                  |
                                                     |  DDR3 buffer  <-- DMA -->  flash driver   |
                                                     |                              |            |
                                                     |                              v            |
                                                     |                    QSPI NOR Flash (W25Q128)|
                                                     +-------------------------------------------+
```

**Data flow**

1. The host sends a UDP command packet (or data payload) to the board.
2. The LwIP RAW receive callback in `udp_perf_server.c` parses the command.
3. Payload data is staged in a DDR3 buffer.
4. `flash.c` erases the required sectors and programs/reads pages over QSPI.
5. Results (data, counts, status) are returned to the host over UDP.

## Hardware Requirements

| Item | Details |
|------|---------|
| Board | Digilent Zybo Z7-10 (Zynq-7000) |
| Flash | Winbond W25Q128 QSPI NOR (16 MB) |
| Memory | On-board DDR3 |
| Network | Ethernet cable (board to PC or router) |
| Programming | Micro-USB (JTAG/UART) |
| Host PC | Windows/Linux with Ethernet port |

## Software Requirements

| Tool | Purpose |
|------|---------|
| Xilinx Vivado (`TODO: version`) | Hardware design and bitstream |
| Xilinx Vitis IDE (`TODO: version`) | BSP and firmware build |
| Python 3.8+ | Host GUI (Tkinter is bundled with most Python installs) |
| Serial terminal (PuTTY / Tera Term) | UART debug output, 115200 8N1 (`TODO: confirm`) |

## Repository Structure

> Adjust to match your actual repository layout.

```
zybo-ethernet-flash-logger/
├── hw/                     # Vivado project / block design / XDC
├── sw/
│   ├── src/
│   │   ├── main.c
│   │   ├── udp_perf_server.c   # LwIP RAW UDP server and command parser
│   │   ├── flash.c             # QSPI NOR flash driver
│   │   └── flash.h
│   └── bsp/                    # Generated BSP (LwIP, qspips drivers)
├── host/
│   └── flash_gui.py            # Python/Tkinter client
├── docs/                       # Project documentation
└── README.md
```

## Hardware Design (Vivado)

- Zynq-7000 Processing System configured with: DDR3, QSPI, Ethernet (GEM), UART
- DMA path for moving data between DDR3 and the flash driver
- Board constraints for Zybo Z7-10 (`TODO: board files / preset used`)
- Export hardware as `.xsa` and import into Vitis

## Firmware (Vitis)

**Network (LwIP RAW mode)**
- Static IP configured in firmware: `TODO: board IP`, netmask `TODO`, gateway `TODO`
- UDP port: `TODO`
- Receive callback parses command byte/opcode and dispatches to the flash layer

**Flash driver (`flash.c`)**
- QSPI controller driver wrapping the W25Q128
- Sector erase (4 KB sectors), page program (256 B pages), and read
- Sector-boundary handling so writes never cross into un-erased regions
- Bounded wait loops with timeouts for flash-ready polling

**Memory**
- Static, pre-allocated DDR3 buffers (no `malloc` on bare-metal)
- Separate TX and RX buffers to avoid aliasing

## Host GUI

A Python/Tkinter application that sends UDP commands to the board and displays responses.

```bash
cd host
python flash_gui.py
```

Set the board IP and UDP port at the top of the GUI (`TODO: defaults`).

## Command Reference

| Command | Description |
|---------|-------------|
| **Write** | Store data into flash at a given address/offset |
| **Read** | Read back a block of data from flash |
| **Dump** | Dump a range of flash contents to the host |
| **Count** | Return the number of stored records/bytes |
| **Search** | Find a pattern/record in flash |
| **Erase** | Erase flash sector(s) or the logging region |

Packet format: `TODO: opcode | address | length | payload`

Quick command-line check before using the GUI:

```python
import socket

BOARD = ("TODO.IP.ADDR.HERE", 0)  # TODO: set IP and port
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.settimeout(2)
s.sendto(b"TODO_COMMAND_BYTES", BOARD)
print(s.recvfrom(2048))
```

## Build and Run

1. **Hardware**: Open Vivado, generate the bitstream, and export the `.xsa` (including bitstream).
2. **Vitis**: Create a platform from the `.xsa`, generate the BSP with **LwIP** and **QSPI** drivers enabled.
3. **Application**: Import the firmware sources, build, and run/debug over JTAG.
4. **Network**: Connect Ethernet and set the host NIC to the same subnet as the board.
5. **UART**: Open the serial terminal to confirm the link and IP are reported.
6. **Host**: Run `flash_gui.py` and issue commands.

## Testing and Validation

- Commands validated individually via direct UDP socket calls before the GUI was built
- Write, then Read-back comparison to verify data integrity
- Erase followed by read to confirm the region returns erased (`0xFF`) values
- Sector-boundary and large-write cases checked
- JTAG debugger used to inspect buffers and flash state

## Known Issues and Fixes

Issues found during debugging of `udp_perf_server.c` and `flash.c`, and how they were addressed:

| Issue | Resolution |
|-------|------------|
| Buffer allocation problems | Switched to static pre-allocated buffers |
| `malloc` unsafe on bare-metal | Removed dynamic allocation |
| TX/RX buffer aliasing | Separated TX and RX buffers |
| Buffer overflow risk | Added length checks before copy/write |
| Incorrect address iteration | Corrected address increments across pages/sectors |
| Sector erase logic errors | Fixed sector-aligned erase calculations |
| Sector boundary handling | Writes split at boundaries |
| Missing timeouts in wait loops | Added bounded polling with timeout |
| Verbose BSP debug output slowing operation | Reduced/disabled BSP debug prints |

## Troubleshooting

| Symptom | Check |
|---------|-------|
| No response from board | Same subnet? Firewall blocking UDP? Link LED on? |
| Read returns `0xFF` | Region erased or not written yet |
| Write corrupts data | Sector not erased before write |
| Throughput slow | Disable verbose UART/BSP prints |
| Hang during flash ops | Check wait-loop timeout and QSPI clock/config |

## Future Work

- Checksum/CRC per record
- Wear-leveling across flash sectors
- Streaming mode with higher-throughput DMA
- Cross-platform packaged GUI

## Author

**Bhanu Prakash Singanapalli**
Final-year ECE student, GITAM University
Email: bhanuprakashsinganapalli@gmail.com
LinkedIn: [linkedin.com/in/bhanu-prakash-singanapalli](https://linkedin.com/in/bhanu-prakash-singanapalli)

## License

`TODO: choose a license (e.g. MIT)`
