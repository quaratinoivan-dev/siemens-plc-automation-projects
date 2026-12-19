# Siemens PLC & Industrial Automation Portfolio

A curated portfolio of industrial automation and control-logic projects developed in **Siemens TIA Portal V15** for **SIMATIC S7-1200** controllers. All logic is documented and exported in human-readable formats so engineers and recruiters can review every network, timer, and I/O assignment directly in the browser without installing TIA Portal.

> **Focus:** Bridging deterministic industrial control (PLCs, HMIs, field I/O) with software-driven simulation, prototyping, and digital-twin workflows.

---

## Author

**Ivan Quaratino**  
B.Sc. Student in Electronic Engineering — *Politecnico di Bari* (2026–present)  
Technical High School Diploma in Mechatronics — *I.I.S. "G.B. Pentasuglia", Matera* (2026)

- **GitHub:** [github.com/quaratinoivan-dev](https://github.com/quaratinoivan-dev)
- **LinkedIn:** [linkedin.com/in/ivan-quaratino-201644415](https://www.linkedin.com/in/ivan-quaratino-201644415/)
- **Email:** quaratinoivan@gmail.com

---

## Projects

| # | Project | Target Hardware | Languages | Source |
|---|---------|-----------------|-----------|--------|
| 01 | **Pedestrian-Requested Traffic Light Controller** | SIMATIC S7-1200 | FBD (orig.), KOP/LAD (orig.), SCL | [View SCL](./projects/01-pedestrian-traffic-light/src/traffic_light_s7_1200.scl) |

### Project 01 — Highlights
- **Control task:** Deterministic pedestrian crossing controller with pushbuttons (`SB1`, `SB2`), vehicle signals (`HL1`–`HL3`), pedestrian signals (`HL4`–`HL5`), and a self-holding request latch (`%M0.0`).
- **Timing & interlocking:** 5 IEC `TON` instance data blocks (`%DB1`–`%DB5`) driving a 5.9 s scaled bench-test cycle (`3.0 s` vehicle yellow, `1.0 s` pedestrian green, `1.9 s` red+yellow transition) plus a `100 ms` minimum vehicle-green lockout timer.
- **Cross-language representation:** Includes all 11 networks transcribed 1:1 into IEC 61131-3 `SCL`, complete with the PLC tag table, timer presets, and equivalent Boolean/LAD/FBD equations in the file header.

Original TIA Portal V15 FBD and KOP/LAD screenshots can be browsed in [`./projects/01-pedestrian-traffic-light/media/`](./projects/01-pedestrian-traffic-light/media/).

---

## Technical Stack

- **Engineering Environment:** Siemens TIA Portal V15
- **Controllers & Hardware:** SIMATIC S7-1200 / S7-1215 DC/DC/Rly, Siemens HMI panels
- **IEC 61131-3 Languages:** FBD, KOP (LAD), SCL, and exposure to IL (AWL)
- **Testing & Prototyping:** PLCSIM simulation workflow, watch/force tables, embedded/firmware tinkering (Arduino IDE / 3D printer firmware), and local AI tooling on Windows

---

## Repository Structure

```text
siemens-plc-automation-projects/
├── README.md
└── projects/
    └── 01-pedestrian-traffic-light/
        └── src/
            └── traffic_light_s7_1200.scl   # Complete SCL source, I/O table & timing notes
```

---

## Transparency & Verification Note

The `.scl` source files in this repository are hand-verified IEC 61131-3 transcriptions reconstructed directly from original **Siemens TIA Portal V15** `FBD` and `KOP/LAD` project screenshots (including scan-cycle behaviors such as single-scan timer resets). Because TIA Portal V15 is not installed on the publishing machine, these text files were not recompiled inside TIA Portal.

---

## Current Learning & Next Steps

Building on this automation foundation during my Electronic Engineering degree, I am currently exploring:
- Linking virtual PLC controllers with physics-based **digital twins** and simulation environments (e.g., NVIDIA Isaac Sim / Omniverse workflows)
- Industrial communication protocols (`OPC UA`, `Modbus TCP`, `PROFINET`) for software-in-the-loop (SIL) testing
- Connecting Python scripts and **AI agent workflows** to simulated equipment loops before physical deployment
