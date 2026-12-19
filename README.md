# Hi there, I'm Tobias 👋

I develop open-source scientific software designed to bridge the gap between raw quantum chemical simulations and publication-grade 3D visualizations & animations.

🌐 **Project Website, Tutorials & Case Studies:** [http://ts-quantum.bplaced.net](http://ts-quantum.bplaced.net)
🎬 **YouTube Channel (3D Animations):** [YouTube](https://youtube.com/@xyz-k6)

### 🧬 The MoleculeSuite Ecosystem

A modular suite built with **Python**, **PyVista / VTK**, **Qt6 (PySide6)**, and **PySCF**—compatible with outputs from **ORCA**, **NWChem**, **Psi4**, **PySCF**, **MOPAC**, and **GPAW / ASE**:

| Tool | Role | Key Capabilities |
| :--- | :--- | :--- |
| **[OrbVista](https://github.com/ts-quantum/OrbVista)** | Interactive 3D Workstation | Volumetric visualization (MOs, ESP, Spin Density), 3D NICS fields & shielding tensors, 2D plane slicing, molecule editor, and interactive BDF trajectory player (`.mp4`, Blender, POV-Ray). |
| **[BatchMol](https://github.com/ts-quantum/BatchMol)** | High-Throughput CLI Engine | Automated trajectory processing with orbital phase stabilization, batch NICS probe placement, and compilation into `.bdf` archives or Blender/POV-Ray assets. |
| **[MolVista](https://github.com/ts-quantum/MolVista)** | Reaction Path GUI | Interactive Kabsch alignment, automated atom mapping, segment stitching, and energy profile splicing for multi-step IRC pathways. |
| **[MolAlign](https://github.com/ts-quantum/MolAlign)** | Trajectory Stitching CLI | Chained "Domino" alignment, automatic trajectory reversal, RMSD-based frame bridging, and batch input generation (`_split.py`). |
| **[MolSuite](https://github.com/ts-quantum/MolSuite)** | Standalone Distributions | Pre-packaged, isolated Python environments for **Linux (x86_64 & ARM64)** and **Windows (x64)** (macOS app bundles are available in each tool's Releases). |

---

### 🔬 Featured Case Studies on the Website
* **Photobiosynthesis of Vitamin D:** Excited- and ground-state reaction pathway reconstruction ($S_1/S_0$ crossing, [1,7]-H-shift, and frontier orbital dynamics).
* **Transient Aromaticity ([1,5]-H-Shift):** Time-resolved 3D NICS shielding tensors and iso-density field mapping along an IRC pathway.
* **Solid-State Ion Mobility ($\text{M}_x\text{WO}_3$ & YSZ):** Periodic DFT supercell relaxations, CI-NEB migration barriers, transition-state vibrational modes, and electronic band structures.
