![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg?style=for-the-badge&logo=python)
![RDKit](https://img.shields.io/badge/Chemoinformatics-RDKit-green.svg?style=for-the-badge)
![NetworkX](https://img.shields.io/badge/Network_Theory-NetworkX-red.svg?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-MSc_Dissertation-orange.svg?style=for-the-badge)

# **Path 2: Scaffold Hopping & Bioisosteric Optimization**
## *Multi-Parametric Lead De-risking of S. aureus Quinolone Resistance NorA Efflux Pump Inhibitors*

![GitHub Release Date](https://img.shields.io/badge/Release_Date-March_2026-blueviolet.svg) ![Python Version](https://img.shields.io/badge/Python-3.10%2B-blue.svg) ![RDKit Version](https://img.shields.io/badge/RDKit-2025.0.1-green.svg) ![Status](https://img.shields.io/badge/Status-Champion_Lead_Identified-brightgreen.svg) ![Focus](https://img.shields.io/badge/Focus-AMR_Adjuvants-red.svg)

---

### **📋 Table of Contents**
1. [**Project Motivation**](#1-project-motivation)
2. [**The Scientific Challenge: Potency-Lipophilicity Trap**](#2-the-scientific-challenge)
3. [**The 6-Phase Optimization Workflow**](#3-the-6-phase-optimization-workflow)
4. [**Digital Bridge: Lead Inheritance**](#4-digital-bridge-lead-inheritance)
5. [**Molecular Surgery: Scaffold Hopping**](#5-molecular-surgery-scaffold-hopping)
6. [**Quantitative Results & KPI Analysis**](#6-quantitative-results--kpi-analysis)
7. [**Data Integrity & Audit Protocol**](#7-data-integrity--audit-protocol)
8. [**Installation & Usage**](#8-installation--usage)

---

### **1. Project Motivation**
Antimicrobial Resistance (AMR) is a critical global health crisis, frequently driven by the over-expression of **NorA efflux pumps** in *Staphylococcus aureus*. While **Path 1** identified raw potential in the ChEMBL database, **Path 2** transitions into active medicinal chemistry. This repository implements a **Multi-Parametric Optimization (MPO)** strategy to ensure that identified inhibitors possess the physicochemical robustness required for clinical viability, moving beyond simple $pIC_{50}$ metrics to focus on **Ligand Efficiency**.

---

### **2. The Scientific Challenge**
A recurring failure in Efflux Pump Inhibitor (EPI) discovery is the **"Grease Trap"**:
* **The Problem:** Potent NorA leads often achieve high $pIC_{50}$ via non-specific hydrophobic interactions (High $cLogP$), leading to poor aqueous solubility and membrane toxicity.
* **The Solution:** Utilizing **Scaffold Hopping** and **Bioisosteric Replacement** to substitute carbon-rich aromatic rings with nitrogen-rich heterocycles, maximizing **Ligand Lipophilicity Efficiency (LLE)**.

---

### **3. The 6-Phase Optimization Workflow**

| Phase | Title | Objective |
| :--- | :--- | :--- |
| **0** | **Environment & Bridge** | Initialization of RDKit and inheritance of the Research Champion. |
| **1** | **Molecular Surgery** | SMARTS-based targeting of the terminal phenyl ring of the scaffold. |
| **2** | **Library Generation** | Automated synthesis of Pyridine, Pyrimidine, and Pyrazine analogs. |
| **3** | **Descriptor Profiling** | Real-time calculation of $MW, cLogP, HAC,$ and $TPSA$. |
| **4** | **Trajectory Analysis** | Mapping the shift in chemical space (LLE vs. Potency). |
| **5** | **Decision Gate** | Applying a "Go/No-Go" protocol based on $LLE > 4.5$ and $cLogP < 3.0$. |
| **6** | **Lead Finalization** | Exporting the **Pyrimidine_Analog** for Path 3 (Conjugation). |

---

### **4. Digital Bridge: Lead Inheritance**
To maintain academic rigor and continuity from the **Beyond Potency** (Notebook 1) study, we "inherit" the primary lead as an internal control:
* **Parent Scaffold:** `CHEMBL5416410`
* **Baseline $pIC_{50}$:** 6.50
* **Baseline $cLogP$:** 3.31
* **Baseline LLE:** 3.19

---

### **5. Molecular Surgery: Scaffold Hopping**
We utilized RDKit's molecular surgery engine to perform precise bioisosteric modifications. By replacing the distal phenyl ring with a **Pyrimidine** system, we modulated the Molecular Electrostatic Potential (MEP) to enhance target-specific binding while lowering lipophilic burden.

**Primary Optimization Metric:**
$$LLE = pIC_{50} - cLogP$$
> **Target Criteria:** Achieving an LLE improvement of > 1.0 units while maintaining $pIC_{50} \ge 6.5$.

---

### **6. Quantitative Results & KPI Analysis**
The optimization trajectory successfully transitioned the scaffold from a "Hit" to a "De-risked Lead":

| Metric | Parent Scaffold | **Champion Lead** | $\Delta$ Variance |
| :--- | :--- | :--- | :--- |
| **Potency ($pIC_{50}$)** | 6.50 | **6.86** | $+5.5\%$ |
| **Lipophilicity ($cLogP$)** | 3.31 | **2.12** | **$-36.0\%$ (Reduced)** |
| **Efficiency (LLE)** | 3.19 | **4.74** | **$+48.5\%$** |
| **Polarity (TPSA)** | 106.51 Å² | **119.39 Å²** | $+12.88$ Å² |

**Scientific Verdict:** The **Pyrimidine_Analog** is designated as the **"Champion Lead"** for further *in vitro* validation due to its superior efficiency-to-potency ratio.

---

### **7. Data Integrity & Audit Protocol**
* **Source Traceability:** Every generated analog is linked via SMARTS strings to the parent `CHEMBL5416410`.
* **Standardization:** All structures were neutralized and canonicalized at physiological pH (7.4) prior to descriptor calculation.
* **Computational Rigor:** 0% data loss during the transition from inheritance to final lead selection.

---

### **8. Installation & Usage**

#### **Setup Environment**
```bash
# Clone the repository
git clone https://github.com/festusoladayoonline-debug/Beyond-Potency-NorA-Path2.git

# Install dependencies via Conda or Pip
pip install rdkit pandas numpy matplotlib seaborn
```

#### **Execution**
1.  Place the inherited CSV from Path 1 in the `/data` folder.
2.  Launch `Beyond_Potency_NorA_Path_2.ipynb`.
3.  Execute all cells to regenerate the **LLE Optimization Trajectory**.

---

***

**#MedicinalChemistry #AMR #LeadOptimization #RDKit #Chemoinformatics #DrugDiscovery**
> *“Beyond Potency: Engineering the balance between molecular affinity and drug-like properties.”*
