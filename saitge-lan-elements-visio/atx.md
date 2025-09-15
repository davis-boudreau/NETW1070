### **ATX Power Connectors and Their Functions**

| **Connector** | **Voltage Rails** | **Function** |
|---------------|-------------------|--------------|
| **24-pin ATX Main Connector** | +3.3V, +5V, +12V, -12V, +5VSB | Powers motherboard, chipset, RAM, PCIe slots, and provides standby power. Includes PS_ON# and PWR_OK signals. |
| **4/8-pin CPU Power (EPS12V)** | +12V | Powers the CPU directly. Required for stable operation of modern processors. |
| **6/8-pin PCIe Power Connector** | +12V | Powers discrete GPUs. High-performance cards may require multiple connectors. |
| **SATA Power Connector** | +3.3V, +5V, +12V | Powers SATA devices like SSDs, HDDs, and optical drives. |
| **Molex Connector (Peripheral)** | +5V, +12V | Powers older HDDs, fans, and accessories. Still used for some legacy or niche devices. |
| **Floppy Drive Connector (Berg)** | +5V, +12V | Powers legacy floppy drives or some fan controllers. Rarely used today. |
| **+5VSB (Standby Power)** | +5V | Always on when PSU is plugged in. Powers USB charging, wake-on-LAN, and motherboard standby functions. |
| **PS_ON# Signal (Green Wire)** | Control Signal | Used to turn the PSU on/off via motherboard or manual switch. |
| **PWR_OK Signal (Gray Wire)** | Status Signal | Indicates that PSU voltages are stable and system can boot. |
| **Ground (Black Wires)** | 0V | Common return path for all voltages. Must be shared across all components. |

---

### Additional Notes

- **Voltage Rails**:
  - **+12V**: Powers motors, fans, CPU, GPU.
  - **+5V**: Powers logic circuits, USB ports.
  - **+3.3V**: Powers RAM, chipset, and some sensors.
  - **-12V**: Legacy support for serial ports and audio.
  - **+5VSB**: Standby power for wake functions.

- **Signal Wires**:
  - **PS_ON#**: Pulled low to activate PSU.
  - **PWR_OK**: Goes high when PSU is ready.

