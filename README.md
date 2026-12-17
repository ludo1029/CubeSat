Markdown
# CubeSat 1U — Hosted Payload Enclosure (SpaceLocker Technical Case)

> **Context:** Technical Design Review Exercise for **SpaceLocker** (*HP-3000 Satellite Mission*)  
> **Scope:** Mechanical housing design, structural & modal FEA simulations (QSL, Modal, Random Vibration), fastener justification, mass optimization, and 2D manufacturing drawings.

---

## 📋 Project Overview & ICD Requirements

<p align="center">
  <img src="icd_hp3000_context.png" alt="HP-3000 Hosted Payload Interface Context" width="55%" />
</p>

The objective of this engineering case study was to design a flight-ready **1U CubeSat enclosure** (*"Mystery Box"*) to host a customer's electronic payload PCB onto the **HP-3000** satellite platform, strictly complying with the **Hosted Payload Interface Control Document (HP-ICD)**:

- **Payload Specifications:**
  - Electronic PCB (`85 g`) with **4 × M3** internal mounting points (PC/104 standard pattern).
  - **4 × ERM8 electrical connectors** that must remain accessible from the top face.
- **Satellite Mechanical Interface:**
  - Maximum external volume: **1U** (`100 × 100 × 100 mm`).
  - External mounting interface: **4 × M5** through-bolts (**A4-70 stainless steel**, ISO 14581).
  - Host satellite interface assumed **infinitely rigid**.
- **Environmental & Qualification Criteria:**
  - **Safety Factor (SF):** $> 1.5$.
  - **Quasi-Static Load (QSL):** Applied at the payload Center of Mass according to $QSL = 12g \times (\text{Total Mass})^{-0.15}$, with an additional **$+2g$** along the rocket thrust axis ($Z$).
  - **Minimum Natural Frequency (Modal Stiffness):** $> 250\text{ Hz}$ for hosted payload boxes with a total mass $< 0.25\text{ kg}$ ($> 180\text{ Hz}$ if $> 0.25\text{ kg}$).

### Modal Frequency Requirements (HP-ICD)
<p align="center">
  <img src="freq.png" alt="HP-ICD Modal Frequency Requirements" width="75%" />
</p>

---

## 📸 CAD Architecture & Design Iterations

Two distinct mechanical architectures were developed in **Al6061-T6** (compared against **Al7075-T6** and **Al6063-T832**) to evaluate mass, stiffness, machinability, and modularity:

### 1. Design 1 — Monobloc CNC Architecture *(Archived / Documentation Only)*
> *Note: The native CAD files for Design 1 are no longer available in this repository; full geometry, mass breakdown, and FEA results are preserved in the Design Review Presentation.*

<p align="center">
  <img src="design1_monobloc_exploded.png" alt="Design 1 Monobloc Exploded View" width="55%" />
</p>

- **Dimensions & Mass:** `100 × 100 × 25 mm` — **196.98 g** total mass in Al6061-T6 (`84.47 g` unibody chassis + `17.51 g` top cover + `95 g` PCB & fasteners).
- **Key Features:** 3-part unibody architecture optimized for 3-axis CNC machining with pocketed side walls and zero assembly play, though non-modular in height.

### 2. Design 2 — Modular Classic CubeSat Architecture *(CAD & 2D Drawings Included)*

<p align="center">
  <img src="image_c1d826.png" alt="Design 2 Assembled View" width="48%" />
  <img src="image_c1d807.jpg" alt="Design 2 Exploded View" width="48%" />
</p>

- **Dimensions & Mass:** `100 × 100 × 35 mm` — **217.16 g** total mass in Al6061-T6 (`73.00 g` base + `33.16 g` top cover + `16.00 g` for 4 truss side walls + `95 g` PCB & fasteners).
- **Key Features:**
  - Standard modular CubeSat frame allowing easy height scalability.
  - Topology-inspired truss cutouts on the four side panels and top plate to remove low-stress material while preserving full top access to all **4 ERM8 connectors**.
  - Complete **2D manufacturing drawing** and Bill of Materials (BOM) provided.

<p align="center">
  <img src="design2_2d_drawing_bom.png" alt="Design 2 2D Manufacturing Drawing and BOM" width="75%" />
</p>

---

## 🧮 Quasi-Static Load (QSL) Calculations & Assumptions

According to the HP-ICD launch environment specifications, loads are applied at the payload Center of Mass across three orthogonal load cases:

| Load Case | Perpendicular Axis 1 [g] | Perpendicular Axis 2 [g] | Thrust Axis Z [g] |
| :--- | :---: | :---: | :---: |
| **1 (X)** | $\pm QSL$ | $0$ | $0$ |
| **2 (Y)** | $0$ | $\pm QSL$ | $0$ |
| **3 (Z)** | $0$ | $0$ | $\pm (QSL + 2)$ |

### Applied Acceleration Values
- **Design 1 — Monobloc ($196.98\text{ g}$):**
  - **X & Y axes:** $12g \times (196.98)^{-0.15} = 5.43g = 53.29\text{ m/s}^2$
  - **Z axis (Thrust):** $12g \times (196.98)^{-0.15} + 2g = 7.43g = 72.91\text{ m/s}^2$
- **Design 2 — Modular ($217.16\text{ g}$):**
  - **X & Y axes:** $12g \times (217.16)^{-0.15} = 5.35g = 52.52\text{ m/s}^2$
  - **Z axis (Thrust):** $12g \times (217.16)^{-0.15} + 2g = 7.35g = 72.14\text{ m/s}^2$

### Simulation Assumptions
1. **Boundary Conditions:** The host satellite mechanical interface is modeled as **infinitely rigid**.
2. **Critical Load Case:** Static FEA evaluation focuses on the **$Z$-axis QSL**, which represents the most critical launch loading direction.

---

## 🔬 Structural & Modal Simulation Results

| Metric | ICD Requirement | Design 1 (Monobloc) | Design 2 (Modular) | Status |
| :--- | :---: | :---: | :---: | :---: |
| **Total Mass (Al6061-T6)** | $< 250\text{ g}$ (target) | **196.98 g** | **217.16 g** | ✅ Pass |
| **Max Von Mises Stress / SF** | $\text{SF} > 1.5$ | $\text{SF} \approx 15$ | $8.30\text{ MPa}$ ($\text{SF} \approx 20$) | ✅ Pass |
| **Max Deflection (QSL Z)** | — | $0.027\text{ mm}$ | $0.030\text{ mm}$ | ✅ Pass |
| **1st Natural Frequency (Mode 1)** | $> 250\text{ Hz}$ | **487.6 Hz** | **441.9 Hz** | ✅ Pass |

<p align="center">
  <img src="design2_fea_von_mises.png" alt="Design 2 Static Von Mises Stress" width="48%" />
  <img src="design2_fea_modal.png" alt="Design 2 First Modal Frequency (441.9 Hz)" width="48%" />
</p>

---

## 🔩 Fastener & Anti-Loosening Justification

- **External Satellite Mounting:** `4 × M5` A4-70 stainless steel bolts tightened to **$4.47\text{ N·m}$**.
- **Internal PCB Mounting:** `4 × M3` A4-70 stainless steel screws tightened to **$0.97\text{ N·m}$**.
- **Anti-Loosening Concept:** Thread-locking adhesive (*Loctite*) combined with self-locking nuts to withstand launch random vibrations (PSD).

---

## 📂 Repository Contents

- `README.md` — Technical overview, ICD compliance matrix, QSL calculations, and simulation summary.
- `Design Review Presentation VF.pptx` — Full engineering presentation (requirements, material trade-offs, FEA plots, and 2D drawings).
- `SpaceLocker_Technical_Meeting_Exercise.pdf` — Original problem statement and HP-3000 Hosted Payload ICD.
- `freq.png` — HP-ICD modal frequency requirements table.
- `image_c1d826.png` & `image_c1d807.jpg` — Assembled and exploded CAD views of Design 2.
- `icd_hp3000_context.png` — HP-3000 satellite payload interface diagram.
- `design1_monobloc_exploded.png` — Exploded CAD render of Design 1 (Monobloc).
- `design2_2d_drawing_bom.png` — 2D manufacturing drawing and Bill of Materials for Design 2.
- `design2_fea_von_mises.png` & `design2_fea_modal.png` — Static stress and modal FEA simulation plots.
- `/CAD/` — Source 3D assembly and part files for **Design 2 (Modular CubeSat)**.
```[cite: 23, 24]
