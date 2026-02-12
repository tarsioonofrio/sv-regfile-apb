# sv-regfile-apb

A **memory-mapped register block** with an **APB3 slave interface**, written in **SystemVerilog**.

This project is meant to be a portfolio-grade example of:
- clean bus protocol handling (APB)
- structured register map
- error handling and side effects
- verification (cocotb + coverage mindset)
- documentation a firmware engineer can use immediately

---

## Overview

`sv-regfile-apb` implements an APB3 peripheral with a register file:

- Standard APB3 handshake: `PSEL`, `PENABLE`, `PREADY`
- Read/write access with `PSLVERR` on invalid accesses
- Optional features:
  - byte strobes (if you extend toward APB4) or word-only policy
  - read-only and write-only registers
  - write-1-to-clear (W1C) bits
  - self-clearing bits
  - interrupt/status bits

The design is parameterizable so you can reuse it as a template for real IP.

---

## APB3 Interface

### Signals
| Signal | Dir | Description |
|---|---:|---|
| `PCLK` | in | APB clock |
| `PRESETn` | in | Active-low reset |
| `PSEL` | in | Peripheral select |
| `PENABLE` | in | Enable phase |
| `PWRITE` | in | 1=write, 0=read |
| `PADDR[ADDR_W-1:0]` | in | Address |
| `PWDATA[31:0]` | in | Write data |
| `PRDATA[31:0]` | out | Read data |
| `PREADY` | out | Ready (0 inserts wait states) |
| `PSLVERR` | out | Error response |

### Timing (APB3 basics)
- **Setup phase**: `PSEL=1`, `PENABLE=0`, address/control stable
- **Access phase**: `PSEL=1`, `PENABLE=1`
- Transfer completes when `PREADY=1` during access phase

This IP defaults to **zero wait states** (`PREADY=1`), but can be extended.

---

## Register Map (example)

Base address is assumed external; internally this block decodes `PADDR`.

| Offset | Name | Access | Reset | Description |
|---:|---|---|---:|---|
| 0x00 | `ID` | RO | 0xABCD_0001 | Peripheral identifier |
| 0x04 | `CTRL` | RW | 0x0000_0000 | Control bits (enable, mode, etc.) |
| 0x08 | `STATUS` | RO | 0x0000_0000 | Status flags |
| 0x0C | `IRQ_EN` | RW | 0x0000_0000 | Interrupt enable |
| 0x10 | `IRQ_ST` | W1C | 0x0000_0000 | Interrupt status (write 1 clears) |

> Replace this table with your actual map once finalized.

---

## Addressing and Errors

- Access to unknown offsets returns:
  - `PSLVERR = 1`
  - `PRDATA = 0` (or a defined error pattern)
- Misaligned access policy:
  - either treated as error, or you can mask low bits (document your choice)

---

## Reset Behavior

On reset:
- RW regs go to their documented reset values
- RO status regs go to 0 unless driven by external logic
- `PSLVERR` deasserted
- `PRDATA` can be 0 (don't-care outside of reads)

---

## Directory Structure

```
.
├── rtl/
│   ├── apb_regfile.sv
│   ├── reg_defs.sv            # register field definitions (optional)
│   └── apb_pkg.sv
├── tb/
│   ├── test_apb_regfile.py    # cocotb tests
│   ├── apb_driver.py
│   └── assertions.sv          # optional SVA bind file
├── sim/
│   └── Makefile
└── docs/
    ├── regmap.md
    └── apb_protocol.md
```

---

## Verification

### What is tested
- Basic read/write to RW registers
- RO registers read behavior
- W1C semantics (if enabled)
- Invalid address error response (`PSLVERR`)
- Randomized accesses for stress
- Reset during idle and during transfers (optional)

### Suggested assertions (SVA)
- APB stability: during access phase, `PADDR/PWRITE/PWDATA` stable when `PREADY=0`
- Response validity: `PSLVERR` only asserted during completed transfers
- No X on outputs after reset deassertion (sanity)

---

## How to Run Simulation

### ModelSim/Questa
From `sim/`:
```bash
make SIM=questa
make waves
```

If you implement coverage flow:
```bash
make coverage
```

---

## Integration Notes

- APB is common in SoCs as a low-bandwidth control bus.
- This register block can front-end your datapath blocks (e.g., the streaming MAC) by exposing:
  - enable/disable
  - mode selection
  - interrupt/status
  - counters

---

## Extending Toward AXI-Lite (optional)

If you want a second repo later:
- `sv-regfile-axil` can reuse the same register definitions and simply change the bus front-end.

---

## License
MIT (or your preferred license).
