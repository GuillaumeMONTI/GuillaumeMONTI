# Guillaume MONTI

Analog IC Design Engineer specializing in Power Management Integrated Circuits (PMIC).

I work on analog and mixed-signal IC design, with experience in:
- Bandgap references
- Temperature Sensors
- LDO regulators
- Power-On Reset (POR)
- Biasing circuits
- Analog IC layout
- Transistor-level simulation and characterization
- Analog IC design for smart-card applications

## Open-source Analog IC Projects

I use SKY130A, Xschem, ngspice, Python, Magic, KLayout, Netgen, and IIC-OSIC-TOOLS to develop and document open-source analog IC design projects.

The goal of these projects is to broaden my knowledge of analog IC design, gain practical experience with circuits and architectures beyond my current professional scope, and develop a reproducible design flow from electrical specifications to physical implementation and post-layout characterization.

### Design methodology

- Start with first-order calculations and ideal circuit models to understand the architecture independently of transistor parasitics.
- Introduce physical PDK devices and optimize the circuit at transistor level.
- Characterize performance across process, voltage, temperature (PVT) and Monte Carlo variations.
- Translate electrical intent into matching, placement, routing and integration constraints.
- Co-optimize circuit parameters and physical implementation, then evaluate the impact of extracted parasitics.
- Document engineering decisions, rejected alternatives, referenced theory, assumptions and verification results.

## AI-assisted analog physical design

Alongside circuit design, I am developing a reusable, designer-driven layout automation methodology using Codex and open-source EDA tools.

The objective is not to generate a layout that merely passes DRC and LVS, but to explore physically meaningful implementations that respect matching, electrical performance, compactness, reliability and integration constraints. The analog designer defines and approves the electrical intent; AI assists with implementation, exploration, analysis and documentation.

### Current achievements — two-stage OTA

- **Electrical design:** ideal architecture and transistor-level implementation completed, including 45 PVT conditions and 2,700 Monte Carlo simulations. The [technical report (R2 rev2)](https://guillaumemonti.github.io/project_2stage_OTA/release/ota08-c3/report/OTA08-C3_editorial-r2-rev2.pdf) documents the design and extracted verification.
- **Physical implementation:** initial OTA layout generated and verified with DRC/LVS during local development; its floorplan was subsequently rejected following human review.
- **Constraint-driven floorplanning:** alternative matrix geometries, compactness, free/maximum/fixed IP dimensions, shared wells, guard rings and peripheral MOS dummies explored.
- **Matching intent:** an initial Xschem annotation and machine-readable constraint workflow qualified on an OTA copy, including netlist-equivalence checks and advisory topology recognition.
- **Electrical–physical co-optimization:** alternative MIM capacitor aspect ratios and folded resistor geometries evaluated with PDK models and standalone physical verification.
- **Routing and reliability methodology:** internal M1/M2 routing, dedicated upper-metal supply distribution, capacitor keep-outs and analytical conductor sizing; independent constraint checks under development.
- **Engineering documentation:** a decision log, equation register and reference library established to capture the rationale, assumptions and evidence behind design choices.

OTA08-C3 covers transistor-level design, matching-aware layout and extracted post-layout verification across PVT and Monte Carlo variations. Released for public engineering review; physical release remains on hold pending two supplemental MIM DRC findings.

### Further development

- Infer candidate matching groups and electrical ratios from schematic topology, complementing explicit designer annotations.
- Explore common unit-device geometries, resistor segmentation and MOS finger/multiplicity alternatives under electrical and physical constraints.
- Provide actionable floorplan feedback to the schematic designer, with electrical requalification before adopting sizing changes.
- Extend the methodology to larger matching arrays, hierarchical analog blocks and common-height IP integration.

## 🗺️ Analog IC Design Roadmap

My portfolio is progressively built from device-level characterization toward complete analog and mixed-signal systems.

| Project | Topic | Status |
|---|---|---|
| [`project_carac_sky130A`](https://github.com/GuillaumeMONTI/project_carac_sky130A) | SKY130 device characterization & modeling | ✅ Completed |
| [`project_2stage_OTA`](https://github.com/GuillaumeMONTI/project_2stage_OTA) | Two-stage OTA: ideal model → transistor design → AI-assisted layout → post-layout characterization | 🔧 Electrical verification documented; physical release on hold. |
| `project_DAC` | DAC architectures, resistor matching arrays & electrical–physical segmentation optimization | 📌 Planned |
| `project_ADC` | ADC architectures, ideal models & transistor implementation | 📌 Planned |
| `project_open_CIS` | CMOS Image Sensor analog signal chain & hierarchical IP integration | 📌 Planned |
| `project_DCDC` | Integrated DC-DC converter fundamentals & design | 📌 Planned |

> The roadmap indicates the intended technical progression of the portfolio, not a fixed release schedule. Projects evolve as new design topics are explored.
